# Security model

Template Operator v2 runs as a single in-cluster controller that renders and applies resources on behalf of consumers. Three things shape its security posture: the trust boundaries the operator relies on, the permissions that bypass those boundaries, and a handful of lifecycle states an administrator should recognise.

## Trust boundaries

| Boundary | What it protects | Enforced by |
|----------|------------------|-------------|
| The provider namespace | Who can publish a `Template` (and therefore expose anything readable by the operator's service account in that namespace). | Standard Kubernetes RBAC on the provider namespace. |
| `targetNamespaces` on each `Template` | Which consumer namespaces are allowed to instantiate the `Template`. | The operator's `TargetNamespaceAllowed` admission check during reconcile. |
| The operator's service account | What the operator itself can read, list, watch, and apply across the cluster. | The `ClusterRole` and `RoleBinding`s installed by the chart. |
| `serviceAccountRef` on a `TemplateInstance` | What that instance's `valueFrom` parameters can read. | The RBAC of the named `ServiceAccount`, which the operator impersonates for parameter reads. |
| The drift webhook | Unauthorized UPDATE and DELETE on resources rendered by `strict` `Template`s. | A cluster-wide `ValidatingWebhookConfiguration` that the chart installs. |

The high-level model: **anyone who can write a `Template` in a provider namespace can make the operator write anything its service account can write, and anyone who can create a `TemplateInstance` without `serviceAccountRef` can make the operator read anything its service account can read** (a `valueFrom` source may name any namespace). Treat both rights as privileged and manage them with RBAC, `targetNamespaces`, and [`serviceAccountRef`](#who-reads-parameter-sources).

## Permissions that bypass enforcement

### `impersonate` on the operator's service account

The drift webhook lets the operator's own service account through unconditionally, otherwise the operator's reverts would block themselves. Any subject with `impersonate` RBAC on the operator's `ServiceAccount` (or on its user identity) can therefore reach the API server as the operator and bypass the webhook entirely.

**Implication**: treat `impersonate` on the operator's `ServiceAccount` as equivalent to bypassing all sync enforcement. The `impersonate` verb is typically only granted to cluster administrators, and that's the boundary that should be maintained.

**Mitigation**: audit `ClusterRole`s and `RoleBinding`s granting `impersonate` on `users` or `serviceaccounts` resources. The operator's service account should not appear in any allow-list for non-administrative subjects.

### Manual removal of finalizers

The operator relies on two finalizers to enforce its lifecycle guarantees (see [Lifecycle](./lifecycle.md#finalizers)). A cluster administrator who manually strips one of these finalizers can:

- Delete a `Template` while `TemplateInstance`s still reference it. Those instances then enter `TemplateResolved=False, Reason=TemplateNotFound` until they are deleted or pointed elsewhere.
- Delete a `TemplateInstance` without triggering rendered-resource cleanup. The rendered resources stay in the cluster, no longer managed, and still carry the operator's labels and annotation.

The drift webhook handles these states by **allowing** the affected request rather than locking it: see [Sync webhook edge cases](./sync.md#webhook-edge-cases-strict-mode). The reasoning is that the resource is already in an inconsistent state with no normal recovery path; denying would lock it permanently. A `templateRef` that names a missing `Template` has the same effect, so treat `update` on `TemplateInstance` as the permission that controls `strict` protection.

Manually removing the operator's finalizers is unsupported and should be reserved for incident recovery.

Rendered resources themselves carry no finalizer. Who may delete one is decided by RBAC and, under `sync.mode: strict`, by the drift webhook.

## Resource adoption is identity-based, disposal is provenance-based

An existing in-cluster resource comes under operator management in one way: a `Template` renders a resource with the same `apiVersion`/`kind`/`name`/`namespace`. The operator applies over the existing object at apply time, and from then on the object is **cascade-deleted** when the owning `TemplateInstance` is deleted. See [Resource adoption](./lifecycle.md#resource-adoption).

The implication for the security model: **a `Template`'s rendered resource names are unrestricted within the consumer's namespace**, and a misnamed template can silently take over and later delete an unrelated resource.

**Mitigation**: include the `TemplateInstance` name in every rendered resource name (`{{ .instance.name }}-config` rather than just `config`), and review new `Template`s before allowing them into a provider namespace.

The reverse direction is closed. The operator deletes or releases an object only when the API server's record shows that the operator itself applied it. A user who puts the operator's ownership labels on an unrelated object cannot make the operator delete that object, and a controller that copies those labels onto its own objects does not lose them. See [Ownership is proven, not assumed](./lifecycle.md#ownership-is-proven-not-assumed).

## Where rendered resources land

`targetNamespaces` controls which namespaces may **instantiate** a `Template` — not where its rendered resources go. A rendered manifest with an explicit `metadata.namespace` is applied to that namespace; one that omits it defaults to the consumer's (see [Default namespace](./gotemplate.md#default-namespace)). The operator applies every rendered resource with **its own service account**, so:

**The RBAC of the service account the operator applies as is the boundary.** Grant it only the namespaces and resource kinds your Templates actually need — that is how you decide where resources may land, and who (by being allowed to author Templates in a provider namespace) can cause those writes. On default chart RBAC the operator can only manage `Template`s/`TemplateInstance`s, read `Namespace`s, check that a `ServiceAccount` exists, and look up its own webhook configuration, so it is inert until you widen it; widen it deliberately and narrowly. This is intended behaviour, not a gap: scope the grant, not the template.

The grant can be namespaced. To find the resources an instance owns, the operator lists each rendered kind only in the namespaces that instance rendered into, so a `Role` and `RoleBinding` in each target namespace are enough for namespaced kinds.

### Optional: an extra guardrail with admission policy

Scoping the operator's RBAC is the primary control. As defence in depth — especially where many Templates share one broadly-permissioned operator — a `ValidatingAdmissionPolicy` can additionally require that a rendered object's namespace matches its owning `TemplateInstance` (or an allow-listed namespace). The operator stamps `templates.v2.stakater.com/instance-namespace` on every rendered object and overwrites any value a template sets, so the policy can trust it:

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: template-operator-v2-write-scope
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: ["*"]
        apiVersions: ["*"]
        resources: ["*"]
        operations: ["CREATE", "UPDATE", "DELETE"]
  variables:
    - name: obj
      expression: 'request.operation == "DELETE" ? oldObject : object'
    - name: owner
      expression: 'variables.obj.metadata.?labels[?"templates.v2.stakater.com/instance-namespace"].orValue("")'
  matchConditions:
    - name: is-operator
      expression: 'request.userInfo.username == "system:serviceaccount:<operator-namespace>:<operator-serviceaccount>"'
    - name: is-rendered-object
      expression: '"templates.v2.stakater.com/instance-namespace" in (request.operation == "DELETE" ? oldObject : object).metadata.?labels.orValue({})'
  validations:
    - expression: 'variables.owner in ["<trusted-namespaces>"] || (has(variables.obj.metadata.namespace) && variables.obj.metadata.namespace == variables.owner)'
      messageExpression: '"template-operator-v2: a TemplateInstance in namespace " + variables.owner + " may only write objects in its own namespace"'
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata: { name: template-operator-v2-write-scope }
spec:
  policyName: template-operator-v2-write-scope
  validationActions: [Deny]
```

## Who reads parameter sources

A `valueFrom` parameter is set on the `TemplateInstance`, and the namespace it reads from is not restricted. Which identity performs the read decides what a tenant can reach:

| `spec.serviceAccountRef` | Identity that reads and watches `valueFrom` sources |
|--------------------------|------------------------------------------------------|
| Omitted | The operator's own service account. Every read permission the operator holds is available to anyone who can create a `TemplateInstance`. |
| Set | The named `ServiceAccount` in the instance's own namespace, through impersonation. That account's RBAC is the limit. |

On a multi-tenant cluster, grant the operator as few read permissions as you can, and require `serviceAccountRef` with an admission policy (Kyverno, OPA Gatekeeper, or a `ValidatingAdmissionPolicy`), so that parameter reads are always scoped to a tenant account.

`serviceAccountRef` changes the identity for parameter reads only. Applies, drift checks, cleanup, and [outputs](./outputs.md) still use the operator's own service account, so scope it as described above.

!!! warning "The `impersonate` grant is powerful"
    `serviceAccountRef` needs the operator to hold the `impersonate` verb on `serviceaccounts`, which the chart does not grant. Granted without a scope, it lets the operator act as **any** `ServiceAccount` in the cluster, the controllers in `kube-system` included, which is equivalent to cluster-admin. Scope it with `resourceNames`, or bind it with a namespaced `Role` in each tenant namespace. See [Granting impersonation](../installation/kubernetes.md#granting-impersonation-for-serviceaccountref).

A `namespaceSelector` parameter does not leak namespace names across tenants. The operator finds the matching namespaces with its own account, but the tenant account reads each one. A namespace it may not list is skipped silently: it does not appear in `status.matchedNamespaces`, and no error names it.

## Secrets and credentials

- The Helm chart-pull `Secret` referenced by `Template.spec.helm.chart.repository.auth.secretRef` lives in the **provider namespace**, never in the consumer namespace. Consumers never need access to registry credentials.
- Parameters resolved through `valueFrom.secretKeyRef` are read at render time and never written back to the cluster, but the resolved value is passed to the template engine. The `valueFrom` reference is set on the `TemplateInstance`, and its namespace is not restricted: if the `Template` writes the parameter into a resource the instance author can read, that author can read any `Secret` the operator can read. Limit who may instantiate such `Template`s with `targetNamespaces`, or set `spec.serviceAccountRef` on the `TemplateInstance` so that `valueFrom` reads use that account's RBAC.
- Parameters marked `exposeInStatus: true` write their resolved value to `status.resolvedParameters[].value`. Never set `exposeInStatus` on a parameter resolved from a `Secret`.
- A `Secret` cannot be an [output](./outputs.md) source. The API refuses it, so the contents of a rendered `Secret` cannot be copied into `status.outputs`.

## See also

- [Lifecycle](./lifecycle.md) for finalizers, ownership labels, and the adoption mechanism.
- [Sync](./sync.md) for drift protection, the webhook, and its edge-case behavior.
- [Parameters](./parameters.md#exposeinstatus-semantics) for `exposeInStatus` semantics.
