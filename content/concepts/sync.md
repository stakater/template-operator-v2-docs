# Sync (drift protection)

By default a `TemplateInstance` is "fire-and-forget": rendered resources are applied once, and any subsequent edit by another controller, a user, or a different operator is left alone. `Template.spec.sync` opts the `Template` into one of two stricter modes that keep the live cluster aligned with the rendered output.

## The three modes

`Template.spec.sync.mode` is `off`, `revert`, or `strict`. It defaults to `off` when `spec.sync` is omitted.

| Mode | Follows `Template`, instance, and source changes? | Reverts drift? | Recreates a deleted resource? | Admission webhook blocks edits? |
|------|---------------------------------------------------|----------------|-------------------------------|----------------------------------|
| `off` | only until the first clean apply | no | no | no |
| `revert` | yes | yes | yes | no |
| `strict` | yes | yes | yes | yes |

The chart installs the admission webhook in every mode, and it sees every rendered resource; it denies a change only when the owning `Template` uses `strict`. Because the webhook uses `failurePolicy: Fail`, the API server rejects UPDATE and DELETE on rendered resources in every mode while the operator is down.

```yaml
spec:
  sync:
    mode: strict
    ignoreFields:
      - metadata.annotations
      - spec.template.spec.containers[*].env
```

## `off`: create once, then frozen

Resources are applied until the first clean pass (every resource applied, nothing left to clean up). The instance then freezes: no input change re-applies anything — not a `Template` edit, not a `TemplateInstance` edit (parameters included), not a change in a `valueFrom` source. Manual edits to the rendered resources survive, and a manually deleted resource stays deleted. The freeze start is recorded in `status.firstAppliedAt`.

To resume management, flip the `Template`'s `sync.mode` to `revert` or `strict`: the next reconcile applies the current render, and all accumulated input changes land at once (overwriting manual edits). Flipping back to `off` freezes again immediately.

Outputs stay live while frozen: the operator keeps reading the rendered resources and refreshing `status.outputs` — for example a `LoadBalancer` IP that is only assigned after the apply.

**Usage**: when other controllers or users own the resources after creation, such as an HPA scaling a `Deployment`'s `replicas`, cert-manager rotating a `Secret`'s `data`, or GitOps editing fields the operator only seeded.

### What counts as the first clean apply

A pass is clean when every rendered resource applied and no leftover resource is waiting to be removed. A failed first apply keeps retrying, and the freeze starts only once a pass is clean. Two outcomes count as clean although they may not be what you intended:

- **A `defaultValue` fallback.** If a parameter's source does not exist yet when the instance first applies (the CRD is not installed, the `Secret` or object is created later, a `RoleBinding` is missing), the instance renders the default and freezes. It does not re-read the source when the source appears or becomes readable. Under `off`, create the sources before the instance, or omit `defaultValue` so that the instance stays `Failed` and retries every 30 seconds until the source resolves.
- **An empty list.** An `objectFieldRef` without `name` that matches nothing yet resolves to an empty list. The instance renders nothing for it, freezes, and does not pick up objects that match later.

`status.firstAppliedAt` is recorded in every mode, so an instance that already applied under `revert` or `strict` freezes at once when the mode changes to `off`.

### What a frozen instance still does

- It refreshes `status.outputs`.
- It reports `Synced=False` with reason `Frozen`. This is the normal state, not an error.
- It keeps `status.observedGeneration` in step with `metadata.generation`, although the change is not applied. Health checks that compare the two, such as the ones that Flux runs, therefore see a settled instance and not one in progress.
- It releases its parameter watches, so a `Secret`, `ConfigMap`, or object that changes afterwards is not observed at all.

Annotating or editing a frozen instance does not re-render it. An instance that is not `Ready` is not frozen: if its `Template` disappears, for example, the instance reports `TemplateNotFound`, and when the `Template` returns the instance is applied in full once more before it freezes again.

### Limitation: templated output sources need `exposeInStatus`

A frozen instance resolves templated output source names (`outputs[].from.name`, `from.namespace`, `fromAll.namespace`) from `status.resolvedParameters` — the parameter values recorded at apply time — never from live values. A parameter referenced in such a template must set `exposeInStatus: true`. Without it, the value is not recorded, the source name cannot be resolved once the instance freezes, and that output fails with a condition message naming the parameter. Outputs with literal source names are unaffected.

Plan for two consequences:

- Adding `exposeInStatus: true` after the freeze does not heal the instance: values are only recorded on a full pass. Cycle the mode (`off` → `revert` → `off`) or recreate the instance.
- An exposed value is readable by anyone who can `get` the `TemplateInstance`. Do not reference a Secret-sourced parameter in an output source name: its value would appear in plain text in status — and in the resource name itself.

## `revert`: continuous reconcile, no admission block

The controller, on every reconcile of the `TemplateInstance`, compares each rendered resource with the live cluster:

1. Fetch the live object. If it is missing or being deleted, apply the desired object.
1. Run a server-side dry-run apply on a copy of the desired object to fill in API-server defaults.
1. Compare the dry-run result with the live object, ignoring `ignoreFields`.
1. If they differ, apply the desired object, overwriting the drift.

External edits are accepted by the API server and then brought back in line with the rendered output on the next reconcile. The webhook does not block edits in this mode, so the edit is not blocked at admission time, the convergence happens during the controller's normal reconcile loop.

The operator watches the rendered kinds in the namespaces it rendered into, so an edit or a delete of a rendered resource triggers a reconcile at once. The watches also resync every 30 seconds, which means an instance under `revert` or `strict` is checked at least that often.

**Usage**: for resources that may legitimately be edited from time to time (for example by a debugging engineer) but must always converge back to the rendered baseline.

!!! note "A deleted resource is created again"
    If someone deletes a rendered resource by hand, the delete completes and the operator applies the resource again on the next reconcile. On operator release v0.0.8 or earlier, the deleted resource stays in `Terminating` and is not created again. That is the old rendered-resource finalizer; see [Resources rendered by v0.0.8 or earlier](./lifecycle.md#resources-rendered-by-v008-or-earlier).

## `strict`: continuous reconcile **plus** admission webhook

Everything `revert` does, plus a `ValidatingWebhookConfiguration` that intercepts UPDATE and DELETE on every resource carrying the operator's ownership label. The webhook:

- Always allows the operator's own service account through (otherwise the operator's own reverts would block themselves).
- Rejects DELETE on managed resources unless their owning `TemplateInstance` is itself being deleted.
- Rejects UPDATE if the change touches any field outside `sync.ignoreFields`.

Users get an immediate API error at admission time rather than a delayed revert.

The rule applies to every writer, not only to people. A controller that writes to the metadata or spec of a `strict` resource is rejected too, so list the fields such a controller owns in `ignoreFields`. Writes to a subresource, such as a controller's `status` update, are not intercepted.

The webhook is a single, **cluster-wide** `ValidatingWebhookConfiguration`, shared by every `strict` `Template`. It matches UPDATE/DELETE on all resources but narrows to managed ones with a `matchConditions` filter on the operator's ownership label, so it only evaluates objects the operator owns. The published Helm chart ships it with that filter in place; take care if you render the chart's manifests yourself, because a build of the webhook without that filter intercepts every write in the cluster.

**Usage**: for mandatory policy resources such as `NetworkPolicy`, `RoleBinding`, or image-pull `Secret`s, where edits should be impossible, not just transient.

!!! warning "`strict` resources and namespace deletion"
    The webhook also rejects the deletes that Kubernetes itself sends when a namespace is removed. A namespace that holds `strict` resources stays in `Terminating` while a `TemplateInstance` in **another** namespace still renders them. Stop rendering into the namespace first, or delete the instance. A fan-out driven by a LIST does this on its own, because a LIST leaves a terminating namespace out and the operator then removes what it rendered there.

### Checking that `strict` is enforced

`strict` depends on the webhook. If the operator runs without `--enable-webhooks`, or the `ValidatingWebhookConfiguration` is missing, edits are no longer rejected and protection degrades to what `revert` gives. A `strict` `Template` reports this on its `EnforcementActive` condition:

| Status | Reason | Meaning |
|--------|--------|---------|
| `True` | `WebhookActive` | A `ValidatingWebhookConfiguration` carries the `sync-enforcement.templates.v2.stakater.com` webhook. The message names it. |
| `False` | `WebhookInactive` | The operator runs without `--enable-webhooks`, or no configuration carries the webhook. |
| `Unknown` | `WebhookStateUnknown` | The operator could not list the webhook configurations. The message quotes the error. |

```bash
kubectl get template <name> -n <provider-namespace> \
  -o jsonpath='{.status.conditions[?(@.type=="EnforcementActive")]}'
```

The condition does not change the `Template`'s phase, and it is removed when the mode is no longer `strict`. It is evaluated when the `Template` reconciles, so after you repair the install, annotate the `Template` to check again. The condition is set on `gotemplate` `Template`s; a Helm `Template` does not report it.

## `ignoreFields`

`sync.ignoreFields` is a list of field paths that are **not** enforced. Changes to those paths are allowed even when sync is on.

Path syntax:

- Dot-separated: `metadata.annotations`, `spec.replicas`.
- Map keys are the literal segment after a dot.
- `[*]` expands over every element of an array; `[0]`/`[1]` target a specific index.

Common examples:

```yaml
sync:
  mode: strict
  ignoreFields:
    - metadata.annotations           # let users add their own annotations
    - metadata.labels                 # let users tag resources
    - spec.replicas                   # let HPA scale the workload
    - spec.template.spec.containers[*].env   # let env be edited
```

The operator always excludes server-managed metadata from the drift comparison even without explicit ignore entries: `resourceVersion`, `managedFields`, `generation`, `uid`, `creationTimestamp`, and `status` are never considered drift.

One annotation is always compared, even when `metadata.annotations` is ignored: a change to the rendered [`deletion-policy`](./lifecycle.md#deletion-policy) annotation counts as drift, so a newly added `Orphan` always reaches the cluster.

!!! note "`ignoreFields` does not protect a field from a re-apply"
    `ignoreFields` only controls drift detection (and, in `strict`, the webhook). When the operator re-applies a resource for another reason, it applies the full render, so a field that the template sets returns to the rendered value. For a field that another controller owns, such as `spec.replicas` under an HPA, leave the field out of the template.

## Ownership metadata used by sync

Every rendered resource is stamped with the following metadata, in every sync mode:

| Metadata | Key | Value |
|----------|-----|-------|
| Label | `templates.v2.stakater.com/instance` | The `TemplateInstance`'s name |
| Annotation | `templates.v2.stakater.com/instance-ref` | `<namespace>/<name>` of the owning `TemplateInstance` |

The webhook keys off both. The label is what the `matchConditions` filter selects on. `instance-ref` lets the webhook find the owning `TemplateInstance` (and through it, the `Template`'s sync config) without listing, and lets the drift watch map a changed resource back to its instance.

The other ownership labels (`instance-uid` / `instance-name` / `instance-namespace`) are covered in [Lifecycle](./lifecycle.md#ownership-metadata-stamped-on-every-rendered-resource).

## The `Synced` condition

A `TemplateInstance` whose `Template.spec.sync.mode` is `revert` or `strict` reports:

```yaml
status:
  conditions:
    - type: Synced
      status: "True"
      reason: SyncActive
      message: "Sync is active; rendered resources are being watched for drift"
```

| Status | Reason | Meaning |
|--------|--------|---------|
| `True` | `SyncActive` | The drift watches are in place. |
| `False` | `SyncActive` | The drift watches could not be set up. The message quotes the error. |
| `False` | `Frozen` | The mode is `off` and the instance is frozen after its first clean apply. |

`Ready` continues to reflect overall reconciliation success. A failed drift revert surfaces through the existing `Applied=False, Reason=ApplyFailed`.

Under `off`, an instance has no `Synced` condition until its first clean apply. After that it reports `Synced=False` with reason `Frozen`. This is the normal state, not an error.

## Webhook certificate

The webhook server needs TLS. The chart always runs the webhook, so every install needs a serving certificate, not only clusters that use `strict`. See [Installation](../installation/overview.md).

## Webhook edge cases (strict mode)

The validating webhook has two paths where it intentionally **allows** a request that you might expect it to reject. Both are unreachable through normal operation, but understanding them matters for the [security model](./security.md).

### Owning Template not found

If the webhook fires on a managed resource and finds the owning `TemplateInstance`, but the referenced `Template` is gone, the webhook allows the request. The sync mode cannot be determined without the `Template`, and denying would permanently lock the resource. This state is only reachable if the `Template`'s finalizer has been manually removed.

### Owning TemplateInstance not found

If the `templates.v2.stakater.com/instance-ref` annotation on a managed resource points at a `TemplateInstance` that no longer exists, the webhook allows the request. No owner means no enforcement is possible. Same root cause as above: a finalizer was bypassed manually, or the labels and the annotation were put on the resource by hand.

In both cases, the controller's normal reconcile path will still surface the issue via the affected `TemplateInstance`'s status.

## Disabling sync

Setting `spec.sync.mode: off` (or removing `spec.sync` entirely) on the `Template` releases the operator's drift watches on every dependent `TemplateInstance`'s rendered resources at the next reconcile. An instance that already applied cleanly freezes in the same pass.

## See also

- [Drift protection](../how-to-guides/drift-protection.md) for choosing a mode and worked `ignoreFields` examples.
- [Lifecycle](./lifecycle.md) for the orphan-cleanup machinery sync mode interacts with.
- [API reference: `SyncConfig`](../reference/api.md#syncconfig).
