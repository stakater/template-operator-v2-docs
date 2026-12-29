# Status

Both `Template` and `TemplateInstance` publish status that follows Kubernetes-standard conventions: a `phase`, an `observedGeneration`, and a list of `conditions[]`. The `TemplateInstance` additionally publishes its resolved parameters, the resources it rendered, where it tracks them, and its outputs.

Two fields summarize the operator's view of a CR:

- `status.conditions[]` carries the detailed state and is the field that automation, alerting, and other controllers should read.
- `status.phase` is a short single-word summary derived from those conditions, suitable for at-a-glance checks and dashboards.

The CRDs define no extra `kubectl get` columns, so read the phase with a JSONPath:

```bash
kubectl get templateinstances.templates.v2.stakater.com my-app -n team-a -o jsonpath='{.status.phase}'
```

## Phase

| CR | Phase values |
|----|--------------|
| `Template` | `Valid`, `Invalid`, `Error` |
| `TemplateInstance` | `Ready`, `Failed` |

`Template` phases:

- `Valid`: spec is well-formed and (for Helm) the source is reachable and the dry-run renders cleanly.
- `Invalid`: the spec itself is broken: bad Go template syntax, a dry run that fails, a `valuesTemplate` that does not render to a YAML mapping, a parameter default that does not match its `type`, or an output field name that is used twice.
- `Error`: a Helm chart could not be pulled, rendered, or validated. The operator retries every 60 seconds.

`TemplateInstance` phases:

- `Ready`: the instance rendered and applied. Conditions that report extra state, such as `OutputsResolved`, `Synced`, or `ParameterWatchesActive`, do not change the phase. Under `sync.mode: off`, a `Ready` instance shows `Synced=False` with reason `Frozen`; this is normal.
- `Failed`: at least one of `TemplateResolved`, `TargetNamespaceAllowed`, `ParametersValid`, `Rendered`, or `Applied` is `False`, or a cleanup is failing (`Ready=False` with reason `DisposalFailed` or `DeletionBlocked`).

## ObservedGeneration

Both CRs publish `status.observedGeneration`. Use it to tell whether the controller has caught up with the latest spec change:

```bash
kubectl get template my-template -o jsonpath='{.metadata.generation}/{.status.observedGeneration}'
```

When the two differ, a reconcile is pending, in progress, or failing.

- A `Template` advances it when it validates.
- A `TemplateInstance` advances it after a pass that applied every rendered resource.
- A frozen `sync.mode: off` instance advances it **without applying the change**. The `Synced` condition with reason `Frozen` reports that; see [Sync](./sync.md#what-a-frozen-instance-still-does).

## Conditions

Each entry follows the standard Kubernetes condition shape: `Type`, `Status` (`True`/`False`/`Unknown`), `Reason`, `Message`, `LastTransitionTime`, `ObservedGeneration`.

### Template conditions

| Type | Status | Reason | Meaning |
|------|--------|--------|---------|
| `ParametersValid` | `True` | `AllParametersResolved` | Every parameter default matches its declared `type`. |
| `ParametersValid` | `False` | `InvalidParameter` | A parameter default does not match its declared `type`. |
| `Valid` | `True` | `ValidationSucceeded` | Spec parsed and validated successfully. |
| `Valid` | `False` | `ValidationFailed` | The template does not parse, the `valuesTemplate` is invalid, the rendered Helm output is not valid YAML, or two outputs use the same field name. |
| `SourceAccessible` | `True` | `RepositoryReachable` | Helm chart was pulled successfully. |
| `SourceAccessible` | `False` | `RepositoryUnreachable` | Helm chart could not be pulled from the configured repository. |
| `DryRunRendered` | `True` | `RenderSucceeded` | Template rendered to valid YAML with dummy parameters. |
| `DryRunRendered` | `False` | `RenderFailed` | Rendering or YAML validation failed during the dry run, or the render carries an invalid [deletion policy](./lifecycle.md#deletion-policy). |
| `DryRunRendered` | `False` | `DryRunSkipped` | A `gotemplate` `Template` has at least one parameter with no literal default, so a dry run with dummy values would not be representative. End-to-end validation happens when the first `TemplateInstance` references it. |
| `EnforcementActive` | `True` | `WebhookActive` | (`sync.mode: strict` only.) The sync-enforcement webhook is in place. |
| `EnforcementActive` | `False` | `WebhookInactive` | (`sync.mode: strict` only.) The webhook is not in place, so `strict` protects no more than `revert`. |
| `EnforcementActive` | `Unknown` | `WebhookStateUnknown` | (`sync.mode: strict` only.) The operator could not check the webhook configuration. |
| `Deleting` | `False` | `DeletionBlocked` | A `TemplateInstance` still references this `Template`, so the finalizer is held and deletion is blocked. |

`EnforcementActive` never changes the phase. See [Sync](./sync.md#checking-that-strict-is-enforced).

### TemplateInstance conditions

| Type | Status | Reason | Meaning |
|------|--------|--------|---------|
| `TemplateResolved` | `True` | `Success` | The referenced `Template` was found. |
| `TemplateResolved` | `False` | `TemplateNotFound` | `spec.templateRef` does not resolve to an existing `Template`. |
| `TargetNamespaceAllowed` | `True` | `Success` | The consumer namespace is permitted by the `Template`'s `targetNamespaces` policy. |
| `TargetNamespaceAllowed` | `False` | `NamespaceNotPermitted` | The consumer namespace is not permitted by the `Template`'s `targetNamespaces` policy. |
| `ParametersValid` | `True` | `AllParametersResolved` | Every parameter resolved, type-validated, and (where applicable) was authorized to override. The message names the parameters that fell back to their `defaultValue`. |
| `ParametersValid` | `False` | `ParameterResolutionFailed` | A `valueFrom` source could not be resolved (missing resource, missing key, JSONPath error, API server error, etc.). |
| `ParametersValid` | `False` | `ParameterAccessDenied` | The identity that reads the parameters lacks RBAC for a source. |
| `ParametersValid` | `False` | `InvalidParameter` | A `type` mismatch, a missing `required` value, an unknown parameter on the `TemplateInstance`, a malformed selector, or a `namespaceSelector` on a cluster-scoped kind. |
| `ParametersValid` | `False` | `OverrideNotAllowed` | The `TemplateInstance` attempted to override a parameter declared with `disableOverride: true`. |
| `ParametersValid` | `False` | `ServiceAccountNotFound` | The `ServiceAccount` named by `spec.serviceAccountRef` does not exist in the instance's namespace. |
| `ParametersValid` | `False` | `ImpersonationNotPermitted` | The operator may not impersonate the `ServiceAccount` named by `spec.serviceAccountRef`. |
| `ParameterWatchesActive` | `True` | `WatchesActive` | Every parameter source is being watched for changes. |
| `ParameterWatchesActive` | `False` | `WatchesPending` | A parameter watch has not synced yet. Normal for the first 30 seconds. |
| `ParameterWatchesActive` | `False` | `WatchesInactive` | A parameter watch does not deliver, usually for lack of `list` / `watch`. Values refresh every 2 minutes instead. |
| `Rendered` | `True` | `Success` | The template body produced parseable YAML. |
| `Rendered` | `False` | `TemplateExecutionFailed` | Template execution returned an error or its output was not valid YAML. |
| `Applied` | `True` | `Success` | Every rendered resource was applied. |
| `Applied` | `False` | `ApplyFailed` | The dry run or at least one apply was rejected by the API server. |
| `Applied` | `False` | `InvalidDeletionPolicy` | A rendered resource carries a `deletion-policy` value that is neither `Delete` nor `Orphan`. Nothing was applied. |
| `Synced` | `True` | `SyncActive` | (`sync.mode: revert` or `strict`.) The drift watches are active. |
| `Synced` | `False` | `SyncActive` | (`sync.mode: revert` or `strict`.) The drift watches could not be set up. |
| `Synced` | `False` | `Frozen` | (`sync.mode: off`.) The instance is frozen after its first clean apply. |
| `OutputsResolved` | `True` | `OutputsResolved` | Every declared output field resolved. |
| `OutputsResolved` | `False` | `OutputResolutionFailed` | At least one output field did not resolve. The message lists each one. |
| `OutputsResolved` | `False` | `OutputsWatchFailed` | The watch on the output sources could not be set up, so values may not refresh on their own. |
| `Ready` | `True` | `Reconciled` | The template rendered and every resource applied. |
| `Ready` | `False` | (propagated) | The first failing condition's reason is copied here, so callers can rely on a single field to detect failure. |
| `Ready` | `False` | `DisposalFailed` | The apply succeeded, but a resource that is no longer rendered could not be deleted or released. |
| `Ready` | `False` | `DeletionBlocked` | The instance is being deleted, and a rendered resource could not be disposed of. |

`Synced`, `OutputsResolved`, and `ParameterWatchesActive` never gate `Ready`. A condition that does not apply is absent: an instance without `valueFrom` parameters has no `ParameterWatchesActive`, and an instance whose `Template` declares no outputs has no `OutputsResolved`.

A failed instance is retried without any action from you. Most failures are retried every 30 seconds; a render error, an apply error, and a refused namespace are retried with an increasing delay.

## ResolvedTemplateRef

`status.resolvedTemplateRef` records the exact `Template` that was rendered, including its generation:

```yaml
status:
  resolvedTemplateRef:
    name: foo-template
    namespace: foo
    generation: 5
```

The `generation` is useful for telling whether a `TemplateInstance` was rendered against the latest spec of the referenced `Template`, or an older one. A frozen `sync.mode: off` instance keeps the generation it was applied with.

## ResolvedParameters

`status.resolvedParameters[]` records the **source** of each parameter after merging:

```yaml
status:
  resolvedParameters:
    - name: replicas                     # used Template default
    - name: dbPassword
      valueFrom:                          # resolved from a Secret
        secretKeyRef:
          name: db-credentials
          key: password
    - name: ingressIP
      valueFrom:
        objectFieldRef:
          apiVersion: networking.k8s.io/v1
          kind: Ingress
          name: my-ingress
          namespace: team-a
          jsonPath: .status.loadBalancer.ingress[0].ip
      usedDefault: true                   # the source could not be read
      fallbackReason: SourceNotFound
```

| Field | Purpose |
|-------|---------|
| `name` | The parameter name. |
| `valueFrom` | The dynamic source, when the instance set one. |
| `value` | The resolved value. Only present with `exposeInStatus: true`. |
| `usedDefault` | `true` when the source could not be read and the value came from `defaultValue`. |
| `fallbackReason` | Why: `AccessDenied`, `SourceNotFound`, or `ResolutionFailed`. See [`defaultValue` semantics](./parameters.md#defaultvalue-semantics). |

The resolved value itself is **not** written to status by default. Set [`exposeInStatus: true`](./parameters.md#exposeinstatus-semantics) on a parameter definition to also record the value:

```yaml
status:
  resolvedParameters:
    - name: name
      value: my-app                       # exposed because exposeInStatus: true
```

Hiding values by default is deliberate, since parameters resolved from a `Secret` may carry credentials. Set `exposeInStatus: true` only on parameters whose resolved values are safe to publish, such as audit-relevant configuration.

The list is cleared while parameter resolution fails, so that it never shows the result of an earlier, different resolution.

## MatchedNamespaces

`status.matchedNamespaces[]` lists the namespaces that the instance's `objectFieldRef.namespaceSelector` parameters matched on the last reconcile, limited to the namespaces the reading identity could list. It answers "why does my instance include or exclude this namespace?":

```yaml
status:
  matchedNamespaces:
    - team-a
    - team-b
```

The field is present only when at least one parameter uses `namespaceSelector`. It is the sorted union over all such parameters, and it holds at most 100 names; a larger set is truncated, and the operator logs that it did so. A namespace that is terminating, or that the reading identity may not list, does not appear.

## RenderedResources

`status.renderedResources[]` lists the resources the operator owns for this `TemplateInstance`. Each entry has the minimum information needed to find and delete the resource later.

```yaml
status:
  renderedResources:
    - apiVersion: v1
      kind: Pod
      name: my-custom-pod
      namespace: team-a
      observedGeneration: 1               # the rendered resource's own metadata.generation
    - apiVersion: v1
      kind: ConfigMap
      name: leftover-config
      namespace: team-a
      status: Failed                       # operator hit an error on this resource and will retry
```

| Field | Purpose |
|-------|---------|
| `apiVersion`, `kind`, `name`, `namespace` | Identity tuple used as the key. |
| `observedGeneration` | The rendered resource's `metadata.generation` at the time of last successful apply. |
| `status` | `""` (successfully applied) or `"Failed"` (operator will retry on the next reconcile). |

This list can hold a maximum of 500 entries. It is the operator's cleanup index for resources owned by this `TemplateInstance`, not a cache of those resources' desired or live state. The version in `apiVersion` and the `status` field are excluded from identity comparison, so a resource that moves to a newer API version, or a previously-failed entry, is matched against the new render output rather than being treated as a separate orphan.

## TrackedResources

`status.trackedResources[]` is where the operator looks for the resources this `TemplateInstance` owns: each kind it rendered, together with the namespace it rendered into.

```yaml
status:
  trackedResources:
    - apiVersion: v1
      kind: ConfigMap
      namespace: team-a
    - apiVersion: apps/v1
      kind: Deployment
      namespace: team-a
    - apiVersion: rbac.authorization.k8s.io/v1
      kind: ClusterRole                   # cluster-scoped: no namespace
```

An entry is persisted **before** the main apply. This way, even if `status.renderedResources` is wiped or becomes stale, the operator still knows where to list when discovering owned resources via the ownership labels. An entry is removed once the instance renders nothing there and owns nothing there. See [Lifecycle](./lifecycle.md#where-the-operator-looks-statustrackedresources) for how discovery and that recovery path work.

## Outputs

`status.outputs` holds the values extracted by the `Template`'s `spec.outputs`, and `status.outputsObservedAt` is the time those values last changed. Both are described in [Outputs](./outputs.md).

## FirstAppliedAt

`status.firstAppliedAt` is set once, at the first clean pass: every rendered resource applied and nothing was left to clean up. Under `sync.mode: off` the instance is frozen from that moment; see [Sync](./sync.md#off-create-once-then-frozen). The field is recorded in every mode.

## Putting it together

A healthy reconcile under `sync.mode: revert` reports:

```yaml
status:
  phase: Ready
  observedGeneration: 3
  firstAppliedAt: "2026-12-01T10:15:00Z"
  resolvedTemplateRef:
    name: foo-template
    namespace: foo
    generation: 5
  resolvedParameters: [...]
  renderedResources: [...]
  trackedResources: [...]
  conditions:
    - { type: TemplateResolved,    status: "True", reason: Success }
    - { type: TargetNamespaceAllowed, status: "True", reason: Success }
    - { type: ParametersValid,     status: "True", reason: AllParametersResolved }
    - { type: Rendered,             status: "True", reason: Success }
    - { type: Applied,              status: "True", reason: Success }
    - { type: Synced,               status: "True", reason: SyncActive }
    - { type: Ready,                status: "True", reason: Reconciled }
```

## See also

- [Outputs](./outputs.md) for `status.outputs` and the `OutputsResolved` condition.
- [Troubleshooting](../troubleshooting.md) maps common failure conditions to fixes.
- [Logs and metrics](../architecture/logs-metrics.md) for the Prometheus series that republish this status.
- [API reference: `TemplateStatus`](../reference/api.md#templatestatus) and [`TemplateInstanceStatus`](../reference/api.md#templateinstancestatus).
