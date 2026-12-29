# Reading Parameters as a Tenant ServiceAccount

By default the operator reads every `valueFrom` source with its own service account. Whatever the operator may read is then available to anyone who can create a `TemplateInstance`. `spec.serviceAccountRef` closes that gap: the instance names a `ServiceAccount` in its own namespace, and the operator reads and watches parameter sources **as that account**. For the model, see [Resolution identity](../concepts/parameters.md#resolution-identity).

## Scenario

Anna's team owns the namespace `team-a`. Her `TemplateInstance` reads a database password from a `Secret` in `team-a`. Bill, the platform admin, does not want the operator to hold cluster-wide read access to `Secret`s.

## 1. Bill lets the operator impersonate the account

The operator needs the `impersonate` verb on the `ServiceAccount`. The chart does not grant it. A `Role` in the tenant namespace keeps the grant inside that namespace:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: template-operator-impersonate
  namespace: team-a
rules:
  - apiGroups: [""]
    resources: ["serviceaccounts"]
    resourceNames: ["tenant-reader"]
    verbs: ["impersonate"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: template-operator-impersonate
  namespace: team-a
subjects:
  - kind: ServiceAccount
    name: template-operator-v2            # the operator's service account
    namespace: template-operator-system
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: template-operator-impersonate
```

Look the operator's service account up; do not assume its name:

```bash
kubectl -n template-operator-system get deployment template-operator-v2-controller-manager \
  -o jsonpath='{.spec.template.spec.serviceAccountName}{"\n"}'
```

The grant can also be made once for all namespaces, through the chart; see [Granting impersonation](../installation/kubernetes.md#granting-impersonation-for-serviceaccountref).

!!! warning
    Never grant `impersonate` on `serviceaccounts` without `resourceNames` in a `ClusterRole`. The operator could then act as any `ServiceAccount` in the cluster, which is equivalent to cluster-admin.

## 2. Anna creates the account and its permissions

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: tenant-reader
  namespace: team-a
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: tenant-reader
  namespace: team-a
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: tenant-reader
  namespace: team-a
subjects:
  - kind: ServiceAccount
    name: tenant-reader
    namespace: team-a
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: tenant-reader
```

`get` is what resolves the parameter. `list` and `watch` let the operator notice a change to the `Secret`. An account with `get` alone still works: the instance reports `ParameterWatchesActive=False` with reason `WatchesInactive`, and the value is refreshed every 2 minutes instead.

## 3. Anna references the account

```yaml
apiVersion: templates.v2.stakater.com/v2alpha1
kind: TemplateInstance
metadata:
  name: app
  namespace: team-a
spec:
  serviceAccountRef:
    name: tenant-reader
  templateRef:
    name: app-template
    namespace: provider
  parameters:
    - name: dbPassword
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: password
```

The account is always looked up in the `TemplateInstance`'s own namespace; the field has no `namespace`.

## 4. Check the result

```bash
kubectl -n team-a get templateinstance app \
  -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}{"\n"}{end}'
```

```console
TemplateResolved=True Success
TargetNamespaceAllowed=True Success
ParametersValid=True AllParametersResolved
Rendered=True Success
Applied=True Success
Ready=True Reconciled
Synced=True SyncActive
ParameterWatchesActive=True WatchesActive
```

This output is for a `Template` with `sync.mode: revert`. Under the default `off`, the instance freezes after its first clean apply and releases its watches: it then reports `Synced=False` with reason `Frozen`, and has no `ParameterWatchesActive` condition.

If Anna points the parameter at a `Secret` in another namespace, the read is made as `tenant-reader` and is refused:

```yaml
status:
  phase: Failed
  conditions:
    - type: ParametersValid
      status: "False"
      reason: ParameterAccessDenied
```

The message quotes the API server's error, which names the account that was denied.

## What can go wrong

| `ParametersValid=False` reason | Cause | Fix |
|--------------------------------|-------|-----|
| `ServiceAccountNotFound` | The named `ServiceAccount` does not exist in the instance's namespace. | Create it, or correct the name. |
| `ImpersonationNotPermitted` | The operator may not impersonate the account. | Add the grant from step 1. |
| `ParameterAccessDenied` | The account lacks RBAC for a source, and the parameter has no `defaultValue`. | Grant the account access, or correct the reference. |

The operator retries each of these every 30 seconds. The first two are reported before any parameter is resolved, so a `defaultValue` does not hide them. A source that the account may not read does fall back to `defaultValue` when one is set, with `fallbackReason: AccessDenied` in `status.resolvedParameters`.

## What the account is used for

Only parameter resolution uses the tenant account: the reads, and the watches on the sources. The operator still applies the rendered resources, checks them for drift, cleans them up, and reads [outputs](../concepts/outputs.md) with its own service account. The operator therefore still needs write access to the kinds the `Template` renders.

With `objectFieldRef.namespaceSelector`, the tenant account needs `list` and `watch` on the target kind in each matched namespace, and no permission on `namespaces`. A matched namespace that it may not list is skipped, without an error.

## Requiring `serviceAccountRef`

On a multi-tenant cluster, an admission policy can require the field in tenant namespaces, so that no instance there reads with the operator's identity:

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: require-serviceaccountref
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: ["templates.v2.stakater.com"]
        apiVersions: ["v2alpha1"]
        resources: ["templateinstances"]
        operations: ["CREATE", "UPDATE"]
  validations:
    - expression: "has(object.spec.serviceAccountRef)"
      message: "spec.serviceAccountRef is required in tenant namespaces"
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: require-serviceaccountref
spec:
  policyName: require-serviceaccountref
  validationActions: [Deny]
  matchResources:
    namespaceSelector:
      matchLabels:
        kind: tenant
```

## See also

- [Parameters: resolution identity](../concepts/parameters.md#resolution-identity).
- [Security model](../concepts/security.md#who-reads-parameter-sources) for the trust boundaries.
- [Parameters and overrides](./parameters-and-overrides.md) for the `valueFrom` sources.
