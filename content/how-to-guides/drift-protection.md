# Drift Protection

Examples of configuring `Template.spec.sync` to control drift on rendered resources. For the three modes, the comparison rules, and what each one does internally, see [Sync](../concepts/sync.md).

!!! warning "Webhook certificate prerequisite"
    `sync.mode: strict` relies on the operator's validating webhook, which needs a TLS certificate. By default the Helm chart issues it through cert-manager: it provisions a self-signed `Issuer` and a `Certificate`, but it does not install cert-manager itself. On OpenShift the service-ca operator can issue the certificate instead; see [Installation](../installation/overview.md).

## Scenario 1: enforce a baseline NetworkPolicy (strict)

Bill wants to publish a `NetworkPolicy` that consumers cannot edit or delete by hand. Strict mode rejects unauthorized edits at the API server.

```yaml
apiVersion: templates.v2.stakater.com/v2alpha1
kind: Template
metadata:
  name: tenant-network-policy
  namespace: provider
spec:
  gotemplate: |
    apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy
    metadata:
      name: deny-cross-tenant
    spec:
      podSelector: {}
      policyTypes: [Ingress]
      ingress:
        - from:
            - namespaceSelector:
                matchLabels:
                  kind: tenant
  sync:
    mode: strict
  targetNamespaces:
    explicit:
      allow:
        literal:
          - team-a
```

An attempt by a consumer to `kubectl edit` the rendered `NetworkPolicy` is rejected by the admission webhook with a message that points back at the owning `TemplateInstance`. The operator's own reconciles pass through unhindered.

```console
$ kubectl -n team-a delete networkpolicy deny-cross-tenant
Error from server (Forbidden): admission webhook "sync-enforcement.templates.v2.stakater.com" denied the request:
resource is managed by sync-enabled TemplateInstance team-a/tenant-network-policy; deletion is not allowed
```

Bill confirms that the webhook is really in place. Without it, `strict` protects no more than `revert`:

```bash
kubectl -n provider get template tenant-network-policy \
  -o jsonpath='{.status.conditions[?(@.type=="EnforcementActive")].status}'
# True
```

## Scenario 2: keep a Deployment in sync but let HPA scale it (revert + ignoreFields)

Bill publishes a `Deployment` and wants the rendered shape preserved on every reconcile, but Anna runs a `HorizontalPodAutoscaler` against it. Without `ignoreFields`, the operator would revert the replica count that the HPA sets. Revert mode plus `ignoreFields` is the right tool.

```yaml
spec:
  gotemplate: |
    apiVersion: apps/v1
    kind: Deployment
    ...
  sync:
    mode: revert
    ignoreFields:
      - spec.replicas
      - metadata.annotations
```

The controller reverts any drift in the rest of the `Deployment` spec on the next reconcile, but leaves `spec.replicas` and `metadata.annotations` to whoever last wrote them.

Leave `replicas` out of the template as well. `ignoreFields` only stops drift detection; when the operator applies the `Deployment` for another reason, a `replicas` value in the template is written again.

If someone deletes the `Deployment` by hand, the operator creates it again on the next reconcile.

## Scenario 3: bootstrap a resource that another controller will own (off)

Bill publishes a `Secret` with an initial credential, and a rotation controller rewrites its `data` later. The default `sync.mode: off` is what Bill wants:

```yaml
spec:
  gotemplate: |
    apiVersion: v1
    kind: Secret
    ...
  # sync omitted -> mode defaults to off
```

Resources are applied once and then left alone: after the first clean apply the instance freezes, and neither `Template` nor `TemplateInstance` changes re-apply anything (see [Sync](../concepts/sync.md)). A resource that is deleted by hand stays deleted.

A frozen instance says so in its status:

```yaml
status:
  firstAppliedAt: "2026-12-01T10:15:00Z"
  conditions:
    - type: Synced
      status: "False"
      reason: Frozen
```

## Scenario 4: roll out a Template change to frozen instances

Bill has changed a `Template` that uses `sync.mode: off`, and wants the existing instances to pick the change up once. He switches the mode on, waits, and switches it off again:

```bash
kubectl -n provider patch template app-template --type merge -p '{"spec":{"sync":{"mode":"revert"}}}'
# every instance applies the current render; manual edits to rendered resources are overwritten
kubectl -n provider patch template app-template --type merge -p '{"spec":{"sync":{"mode":"off"}}}'
# instances that applied cleanly freeze again at once
```

Check `status.resolvedTemplateRef.generation` on an instance to confirm that it rendered the new `Template` generation before you switch back.

## Verifying that sync is active

When `sync.mode` is `revert` or `strict`, the `TemplateInstance` reports a `Synced` condition:

```yaml
status:
  conditions:
    - type: Synced
      status: "True"
      reason: SyncActive
```

The `Ready` condition continues to reflect overall reconciliation success.

## Disabling sync without unbinding resources

Changing `Template.spec.sync.mode` back to `off` (or removing `spec.sync` entirely) releases the drift watches on the next reconcile. The rendered resources stay in place; they are no longer enforced, and an instance that already applied cleanly is frozen from that point.

## See also

- [Sync](../concepts/sync.md) for the model, the three modes, and how the webhook works in strict mode.
- [API reference: `SyncConfig`](../reference/api.md#syncconfig).
