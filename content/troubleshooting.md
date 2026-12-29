# Troubleshooting

When a `Template` or `TemplateInstance` isn't behaving as expected, start by reading its `status`. The operator records every failure as a condition with a specific `reason`, and the sections below are indexed by that reason. Each entry names the cause and the action that resolves it.

For the full catalogue of conditions and what each one means, see [Status](./concepts/status.md).

## Where to start

When something isn't working:

1. **Read `status.phase`** with `kubectl get -o jsonpath='{.status.phase}'`. `Valid`/`Ready` means the operator is happy. `Invalid`, `Error`, or `Failed` means there's something to fix.
1. **Read `status.conditions[]`** with `kubectl describe` or `kubectl get -o yaml`. Find the first condition with `status: False`. Its `reason` field is the key to the entry below.
1. **Look up that reason** in the section for your CR (`Template` or `TemplateInstance`).
1. **If nothing matches**, drop to [Operational](#operational) for issues that don't show up in `status`, or check the controller logs.

## Gathering information

```bash
# Status, conditions, and the rendered-resources list
kubectl describe template <name> -n <provider-namespace>
kubectl describe templateinstance <name> -n <consumer-namespace>

# Every condition of an instance on one line each
kubectl get templateinstance <name> -n <consumer-namespace> \
  -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}: {.message}{"\n"}{end}'

# Controller logs
kubectl logs -n template-operator-system deploy/template-operator-v2-controller-manager

# Resources owned by a TemplateInstance (across all GVKs)
kubectl get <kind> -A -l templates.v2.stakater.com/instance-uid=<uid>
```

The instance UID is in `kubectl get templateinstance <name> -o jsonpath='{.metadata.uid}'`. The kinds and namespaces to look in are listed in the instance's `status.trackedResources`.

The operator records no Kubernetes `Event`s; the conditions and the controller logs are the sources of truth.

!!! note "OpenShift"
    OpenShift has its own `Template` and `TemplateInstance` kinds. In the commands on this page, use the full resource names `templates.templates.v2.stakater.com` and `templateinstances.templates.v2.stakater.com`.

## Template

### `Valid=False, Reason=ValidationFailed`

**Cause**: `spec.gotemplate` failed to parse, `spec.helm.valuesTemplate` failed to parse or render, the rendered Helm output is not valid YAML, or two entries in `spec.outputs` use the same field name. The `Message` quotes the error.

**Resolution**: correct the named field. Output field names must be unique across all outputs of the `Template`.

### `ParametersValid=False, Reason=InvalidParameter` (on a Template)

**Cause**: a parameter's literal `value` does not match its declared `type`, for example a string for `type: array`.

**Resolution**: correct the default or the type. The `Message` names the parameter.

### `DryRunRendered=False, Reason=RenderFailed`

**Cause**: the template parses but executing it with the parameter defaults fails or produces invalid YAML. Common culprits are missing whitespace inside `{{ }}`, a `range` or `if` that emits a fragment outside any document, or an unquoted string containing `:`. A rendered `deletion-policy` annotation with a value other than `Delete` or `Orphan` is reported here too.

**Resolution**: render the template locally with `helm template` (for Helm) or with a small Go test that mirrors the operator's engine (see [Testing Templates](./how-to-guides/testing-templates.md)), using the same `.parameters` / `.instance` shape, and inspect the output.

### `DryRunRendered=False, Reason=DryRunSkipped`

**Cause**: at least one parameter has no literal default, so a dry run with dummy values would not be representative. This is informational, not an error.

**Resolution**: none. The `Template` is `Valid` overall; end-to-end validation happens when the first `TemplateInstance` references it.

### `SourceAccessible=False, Reason=RepositoryUnreachable`

**Cause**: the Helm chart could not be pulled. The `Message` quotes the underlying error.

**Resolution**: check each of these in turn:

- `spec.helm.chart.repository.url` matches `^(https?|oci)://`.
- `spec.helm.chart.repository.version` follows `SemVer` 2 (`MAJOR.MINOR.PATCH`). Ranges and `latest` are rejected.
- For private repositories, `auth.secretRef` is set and the `Secret` lives in the same namespace as the `Template`.
- The auth `Secret` carries the right keys: `username` + `password` (for basic auth and token-based registries, where the token goes in `password`), or `.dockerconfigjson` (for OCI registries with a docker config).

The reconcile retries every 60 seconds, so transient registry outages self-heal.

### `EnforcementActive=False, Reason=WebhookInactive`

**Cause**: the `Template` uses `gotemplate` with `sync.mode: strict`, but the admission webhook is not in place: the operator runs without `--enable-webhooks`, or no `ValidatingWebhookConfiguration` carries the `sync-enforcement.templates.v2.stakater.com` webhook. Edits to rendered resources are not rejected; they are only reverted, as under `revert`.

**Resolution**: install the operator from the published chart, which enables the webhook. Then annotate the `Template` to evaluate the condition again. `Reason=WebhookStateUnknown` means the operator could not list the webhook configurations; check its RBAC.

### `Deleting=False, Reason=DeletionBlocked`

**Cause**: a `TemplateInstance` still references this `Template`. The operator holds the finalizer until those instances are gone.

**Resolution**: list the dependent instances, delete them first, then re-run `kubectl delete template`:

```bash
kubectl get templateinstances -A \
  -o jsonpath='{range .items[?(@.spec.templateRef.name=="<template-name>")]}{.metadata.namespace}/{.metadata.name}{"\n"}{end}'
```

## TemplateInstance

### `TemplateResolved=False, Reason=TemplateNotFound`

**Cause**: `spec.templateRef` doesn't point to an existing `Template`.

**Resolution**: confirm name, namespace, and that the `Template` is applied. The reconcile retries every 30 seconds, so creating the missing `Template` fixes the instance automatically.

### `TargetNamespaceAllowed=False, Reason=NamespaceNotPermitted`

**Cause**: the consumer namespace is not in `Template.spec.targetNamespaces`.

**Resolution**: either widen the `Template`'s policy (add to `explicit.allow.literal`, or apply a matching label to the consumer namespace), or move the `TemplateInstance` to a permitted namespace. The operator retries a refused instance with an increasing delay, and at once when the `Template` or the `TemplateInstance` changes. A new label on the namespace is picked up by the next retry.

### `ParametersValid=False, Reason=ParameterResolutionFailed`

**Cause**: a `valueFrom` source could not be resolved. Common per source:

- `secretKeyRef` / `configMapKeyRef`: the resource doesn't exist, or the `key` is missing.
- `objectFieldRef` (GET): the named resource doesn't exist, or the JSONPath matched nothing.
- `objectFieldRef` (LIST): objects were listed but the JSONPath matched none of them, or the GVK isn't registered. A LIST that finds no objects is not an error: it resolves to an empty list.
- Any source: the API server was unreachable or returned a server error. `defaultValue` does not cover this case.

**Resolution**: create the missing source. For optional sources, set `defaultValue` alongside `valueFrom` so the resolution falls back instead of failing. The operator retries every 30 seconds.

### `ParametersValid=False, Reason=ParameterAccessDenied`

**Cause**: the identity that reads the parameters is not allowed to read a `valueFrom` source. That identity is the `ServiceAccount` named by `spec.serviceAccountRef`, or the operator's own service account when the field is not set. The `Message` quotes the API server's error, which names the denied account.

**Resolution**: grant that account `get` on the source (and `list` / `watch` for change detection), or correct the reference. See [Parameters: RBAC](./concepts/parameters.md#rbac).

### `ParametersValid=False, Reason=ServiceAccountNotFound`

**Cause**: `spec.serviceAccountRef` names a `ServiceAccount` that does not exist in the `TemplateInstance`'s namespace. A `defaultValue` does not hide this failure.

**Resolution**: create the `ServiceAccount`, or correct the name. The operator retries every 30 seconds.

### `ParametersValid=False, Reason=ImpersonationNotPermitted`

**Cause**: the instance sets `spec.serviceAccountRef`, but the operator's own service account lacks the `impersonate` verb on that `ServiceAccount`. The chart does not grant it.

**Resolution**: grant it, scoped as narrowly as you can. See [Granting impersonation](./installation/kubernetes.md#granting-impersonation-for-serviceaccountref).

### `ParametersValid=True`, but the message says `defaultValue used for: ...`

**Cause**: a `valueFrom` source could not be read, and the parameter fell back to its `defaultValue`. The instance is `Ready`, but it was rendered with the default. `status.resolvedParameters[]` shows `usedDefault: true` and a `fallbackReason`.

**Resolution**: fix the source according to the reason: create it (`SourceNotFound`), grant access (`AccessDenied`), or correct the key or JSONPath (`ResolutionFailed`). Under `sync.mode: revert` and `strict`, the operator picks the real value up within 2 minutes. Under `off`, the instance is frozen with the default; see [the first clean apply](./concepts/sync.md#what-counts-as-the-first-clean-apply).

### `ParameterWatchesActive=False, Reason=WatchesInactive`

**Cause**: the identity that reads the parameters can `get` a source but cannot `list` and `watch` its kind, so the operator cannot observe changes. The instance is still `Ready`. Values are refreshed every 2 minutes instead of at once.

**Resolution**: grant `list` and `watch` on the kind in the source's namespace, or accept the slower refresh. `Reason=WatchesPending` in the first 30 seconds after a change is normal.

### `ParametersValid=False, Reason=InvalidParameter`

**Cause**: a parameter failed type validation, a `required: true` parameter was not overridden, or the `TemplateInstance` referenced a parameter name that isn't declared on the `Template`. A malformed `namespaceSelector` or `labelSelector`, and a `namespaceSelector` on a cluster-scoped kind, are reported with this reason too. The `Message` identifies the offending parameter; for an undeclared name it reads `parameter not defined in template`.

**Resolution**: supply a value that matches the parameter's declared `type`, override every `required: true` parameter, and only reference declared parameter names. A literal `value` is a string and cannot satisfy `type: array` or `type: object`.

### `ParametersValid=False, Reason=OverrideNotAllowed`

**Cause**: the `TemplateInstance` tried to override a parameter declared with `disableOverride: true`.

**Resolution**: remove the override from the `TemplateInstance`. If per-instance values are genuinely needed, the platform team should remove `disableOverride: true` on the `Template`.

### `Rendered=False, Reason=TemplateExecutionFailed`

**Cause**: the template parses but executing it with the resolved parameters fails. Common: a reference to a key that does not exist (the `Message` then contains `map has no entry for key`), `range` over a value that is not a list, or `valuesTemplate` output that isn't a YAML mapping at the top level.

**Resolution**: inspect the `Message`. Read optional values through `index`, for example `{{ index .instance.labels "env" | default "dev" }}`, and confirm `valuesTemplate` renders to a mapping. See [missing keys are an error](./concepts/gotemplate.md#missing-keys-are-an-error).

### `Applied=False, Reason=ApplyFailed`

**Cause**: the API server rejected at least one of the rendered manifests. The `Message` quotes the apply error: schema validation, RBAC, or admission webhooks from other operators. A message that starts with `Dry-run failed` means the render was rejected before anything was written, so the earlier resources are untouched.

**Resolution**: read the conditions, correct the rendered output (usually by editing the `Template`), and the next reconcile applies cleanly. A `forbidden` error means the operator's service account lacks a permission on the rendered kind; see [Granting permissions to rendered kinds](./installation/kubernetes.md#granting-permissions-to-rendered-kinds).

### `Applied=False, Reason=InvalidDeletionPolicy`

**Cause**: a rendered resource carries the annotation `templates.v2.stakater.com/deletion-policy` with a value other than `Delete` or `Orphan`. The values are case-sensitive. Nothing was applied.

**Resolution**: correct the value in the `Template`, or in the parameter that supplies it. See [Keeping resources on delete](./how-to-guides/keeping-resources-on-delete.md).

### `Ready=False, Reason=DisposalFailed`

**Cause**: the apply succeeded, but a resource that is no longer rendered could not be deleted or released. The entry stays in `status.renderedResources` with `status: Failed`. Usual causes: another controller's webhook rejects the delete, the operator lacks `delete` or `update` on the kind, or the live object carries a `deletion-policy` value that is not valid.

**Resolution**: remove the obstacle. The operator retries every 30 seconds.

### `Ready=False, Reason=DeletionBlocked`

**Cause**: the `TemplateInstance` is being deleted, and one of its rendered resources could not be disposed of. The instance stays in `Terminating`. The `Message` names the resource and the error.

**Resolution**: remove the obstacle named in the message; the operator keeps retrying. See also [`TemplateInstance` stuck terminating](#templateinstance-stuck-terminating).

### `OutputsResolved=False`

**Cause**: an output field did not resolve. The `Message` gives the cause for each field. The instance stays `Ready`; outputs never fail it.

**Resolution**: a value that is not there yet resolves on its own, and the operator checks every 30 seconds. For anything else, correct the output in the `Template`: the JSONPath, the source name, or a `keyTemplate` that gives two sources the same key. Under `sync.mode: off`, a parameter used in an output source name needs `exposeInStatus: true`. See [Outputs](./concepts/outputs.md#the-outputsresolved-condition).

## Drift protection

### A legitimate edit is rejected in `strict` mode

**Cause**: the validating webhook rejects UPDATE/DELETE on managed resources except for the operator itself and for fields listed in `sync.ignoreFields`.

**Resolution**: add the field path to `sync.ignoreFields` on the `Template`. The change takes effect at once.

### `Synced` condition is missing

**Cause**: `Synced=True` is only published when `Template.spec.sync.mode` is `revert` or `strict`. Under `off`, an applied instance shows `Synced=False` with reason `Frozen`, and an instance that has not applied cleanly yet has no `Synced` condition.

**Resolution**: set `spec.sync.mode` to `revert` or `strict` on the `Template`.

### A change to the Template or the instance is not applied

**Cause**: the `Template` uses the default `sync.mode: off`, and the instance is frozen after its first clean apply (`Synced=False`, reason `Frozen`). A frozen instance ignores `Template` edits, its own spec edits, and parameter-source changes. `status.observedGeneration` still follows `metadata.generation`, so the instance looks settled.

**Resolution**: set `sync.mode` to `revert` or `strict`. To apply a change once, switch the mode on and off again; see [Drift protection](./how-to-guides/drift-protection.md#scenario-4-roll-out-a-template-change-to-frozen-instances).

### A deleted rendered resource does not come back

**Cause**: under `sync.mode: off`, a rendered resource that is deleted by hand stays deleted. Under `revert` and `strict` the operator creates it again.

**Resolution**: use `revert` or `strict` for resources that must exist.

### A namespace with rendered resources is stuck in `Terminating`

**Cause**: the namespace holds resources of a `strict` `Template`, and the `TemplateInstance` that renders them lives in another namespace. The webhook rejects the deletes that Kubernetes sends for the namespace's content.

**Resolution**: stop rendering into the namespace, or delete the instance. See [Sync](./concepts/sync.md#strict-continuous-reconcile-plus-admission-webhook).

### External edits keep being reverted in `revert` mode

This is the intended behavior. The operator reverts each change to a field that the template sets.

**Resolution**: if a field should be edited freely, add it to `sync.ignoreFields`.

## Operational

### Stuck reconcile or status not updating

**Cause**: the controller has stopped progressing, or is repeatedly hitting the same error.

**Resolution**: compare `status.observedGeneration` to `metadata.generation`. If they don't converge, check the controller logs for repeated `failed to ...` errors with the same text. `Failed to set up parameter watches` is non-fatal but means external changes to that source won't trigger re-reconciliation; the `ParameterWatchesActive` condition reports the same state on the instance.

### Render uses stale parameter values

**Cause**: a `Secret` or `ConfigMap` change isn't being picked up.

**Resolution**: check the `Template`'s `sync.mode` first. Under `off`, the instance is frozen after its first clean apply and ignores source changes (`Synced=False`, reason `Frozen`); set the mode to `revert` or `strict` to apply them. Otherwise, confirm the operator's RBAC includes `get`/`list`/`watch` on the GVK in the relevant namespace. For an `objectFieldRef` on a CRD, confirm the CRD is installed. To force an immediate reconcile:

```bash
kubectl annotate templateinstance <name> -n <namespace> \
  reconcile.stakater.com/timestamp="$(date -Iseconds)" --overwrite
```

### Failed orphan stuck in `status.renderedResources`

**Cause**: a previously-rendered resource cannot be deleted. Most commonly another operator's webhook is blocking the delete, or the operator lacks the permission.

**Resolution**: inspect any blocking admission webhooks and the operator's RBAC. The operator retries deletion automatically once the obstacle is removed.

### A labelled object is not cleaned up

**Cause**: the object carries the operator's `instance-uid` label, but the operator did not apply it: another controller copied the label onto it, or someone added it by hand. The operator leaves such an object in place and logs `Skipping resource this instance cannot prove it applied`.

**Resolution**: none is needed; the object belongs to whoever created it. See [Ownership is proven, not assumed](./concepts/lifecycle.md#ownership-is-proven-not-assumed).

### A namespace that should match a `namespaceSelector` is missing

**Cause**: `status.matchedNamespaces` lists only the namespaces that matched **and** that the reading identity could list. A namespace is left out when it is terminating, or when the identity lacks `list` on the target kind there. The list is also cut off at 100 names.

**Resolution**: check the namespace's labels and its phase, and grant the reading identity `list` and `watch` on the target kind in that namespace. The operator re-checks a skipped namespace every 2 minutes.

### A rendered resource is stuck in `Terminating`

**Cause**: a finalizer holds the resource. If it is `templates.v2.stakater.com/template-instance-resource`, operator release v0.0.8 or earlier put it there. Those releases put it on every rendered resource, and a resource that was deleted by hand then stayed in `Terminating`. The current operator removes the finalizer on the first reconcile of the owning instance. Under `revert` and `strict` it cannot see the finalizer when `sync.ignoreFields` contains `metadata.finalizers`. A finalizer of another controller is not the operator's to remove.

**Resolution**: read the finalizers on the resource, and check the operator version (see [Reporting a bug](#reporting-a-bug) for the command). On v0.0.8 or earlier, upgrade the operator: the current operator removes the finalizer, the delete finishes, and the resource is created again once. On a later version, remove `metadata.finalizers` from `sync.ignoreFields`. To free one resource before an upgrade, or when no `TemplateInstance` owns the resource any more, remove the finalizer by hand; see [Recovery procedures](#recovery-procedures). See also [Resources rendered by v0.0.8 or earlier](./concepts/lifecycle.md#resources-rendered-by-v008-or-earlier).

### `TemplateInstance` stuck terminating

**Cause**: the operator can't dispose of one or more rendered resources. The instance reports `Ready=False` with reason `DeletionBlocked`, and the `Message` names the resource.

**Resolution**: clear the underlying obstacle (a rejecting webhook, a missing permission, or an invalid `deletion-policy` value on the rendered resource), then the operator finishes the cleanup. If you must recover manually, see [Recovery procedures](#recovery-procedures).

## Recovery procedures

### Force an immediate reconcile

```bash
kubectl annotate templateinstance <name> -n <namespace> \
  reconcile.stakater.com/timestamp="$(date -Iseconds)" --overwrite
```

Annotation changes are part of the controller's predicate set, so this re-enqueues the instance without changing its spec. It does not re-apply an instance that is frozen under `sync.mode: off`.

### Strip a stuck finalizer (last resort)

If the operator cannot finish cleanup and you have confirmed there's no other way forward:

```bash
kubectl patch <kind> <name> -n <ns> \
  --type=json -p='[{"op":"remove","path":"/metadata/finalizers"}]'
```

!!! note "Reach for this only when nothing else works"
    Manual finalizer stripping bypasses the operator's cleanup guarantees. The resource may be removed from the API server while other controllers still hold references to it. Capture the controller logs and the affected resource before running this command, and file a bug report — the operator should not need this in normal operation.

## Reporting a bug

When opening an issue, attach:

- Operator version (`kubectl get deploy template-operator-v2-controller-manager -n template-operator-system -o jsonpath='{.spec.template.spec.containers[0].image}'`).
- Kubernetes version (`kubectl version`).
- The full `Template` and `TemplateInstance` YAMLs (redact secrets).
- The `status` of both CRs at the time of the failure.
- Controller logs from around the time of the failure.
- Any events for the affected resources (`kubectl get events -n <namespace>`).

Raise the report through [Stakater Support](https://support.stakater.com/).
