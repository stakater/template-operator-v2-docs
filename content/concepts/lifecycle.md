# Lifecycle

Template Operator v2 owns the resources it renders. Owning them means it has to know when to clean up, when a `TemplateInstance` is deleted, when a `Template` is updated to render fewer resources, when an apply fails partway through. This page covers the machinery the operator uses to make those guarantees.

## Finalizers

Two finalizers are involved.

| Finalizer | Placed on | Purpose |
|-----------|-----------|---------|
| `templates.v2.stakater.com/finalizer` | `Template` | Blocks deletion while any `TemplateInstance` references this `Template`. |
| `templates.v2.stakater.com/template-instance` | `TemplateInstance` | Triggers the cleanup pipeline (dispose of every rendered resource) before the API server removes the `TemplateInstance`. |

Rendered resources carry **no** finalizer. A rendered object can be deleted by anyone the admission webhook lets through, and the delete completes at once; see [A rendered resource deleted by hand](#a-rendered-resource-deleted-by-hand).

A rendered object that carries the finalizer `templates.v2.stakater.com/template-instance-resource` got it from operator release v0.0.8 or earlier; see [Resources rendered by v0.0.8 or earlier](#resources-rendered-by-v008-or-earlier).

## Deletion of a Template is blocked while in use

A `Template` cannot be deleted while any `TemplateInstance` references it. The operator holds its finalizer and publishes:

```yaml
status:
  conditions:
    - type: Deleting
      status: "False"
      reason: DeletionBlocked
      message: "Template is referenced by 3 TemplateInstance(s) and cannot be deleted"
```

Delete the dependent `TemplateInstance`s first, then the `Template`. The operator checks again every 30 seconds.

## Ownership metadata stamped on every rendered resource

Every rendered resource is stamped with four labels and one annotation, in every sync mode. A value that the template sets for one of these keys is overwritten.

| Metadata | Key | Value |
|----------|-----|-------|
| Label | `templates.v2.stakater.com/instance-uid` | UID of the owning `TemplateInstance` |
| Label | `templates.v2.stakater.com/instance-name` | `metadata.name` of the owning `TemplateInstance` |
| Label | `templates.v2.stakater.com/instance-namespace` | `metadata.namespace` of the owning `TemplateInstance` |
| Label | `templates.v2.stakater.com/instance` | `metadata.name` of the owning `TemplateInstance`; the admission webhook selects on it |
| Annotation | `templates.v2.stakater.com/instance-ref` | `<namespace>/<name>` of the owning `TemplateInstance` |

The labels let the operator find a resource later, even if `status.renderedResources` is stale or lost. How the webhook uses the label and the annotation is covered in [Sync](./sync.md#ownership-metadata-used-by-sync).

## How rendered resources are applied

The operator uses server-side apply as the field manager `template-operator` and takes ownership of every field it writes. Conflicts with another field manager resolve in favor of the operator: edits made by something else are taken back the next time the operator applies. For `sync.mode: off` that never happens after the first clean apply — the instance freezes and applies nothing further (see [Sync](./sync.md)); for `revert` and `strict` it happens whenever the operator finds drift.

Before anything is written, the whole render is validated with a server-side dry run. If one object is rejected, nothing is applied, the previously rendered resources stay as they are, and the `TemplateInstance` reports `Applied=False, Reason=ApplyFailed`. The operator tries again after 30 seconds.

## Ownership is proven, not assumed

The operator deletes or releases only the resources it applied itself. It finds candidates in two places: objects that carry its `instance-uid` label, and the instance's own `status.renderedResources` list. Neither is proof. Another controller can copy a parent's labels onto a child object that it creates, and a status entry is only a name match.

A candidate is disposed of only if the API server records, in the object's `managedFields`, that the operator's own server-side apply owns the `instance-uid` label. The consequences:

- An object that only carries a **copied** label is skipped and left in place. Some controllers copy the labels of a rendered object onto objects they create from it.
- An object that was **labelled by hand**, or pasted from an exported rendered object, is not adopted and not deleted.
- An object that the operator **released** fails the proof too, because the release removes the label. A stale status entry for it causes no deletion.
- An object whose `instance-uid` label names a **different instance that still exists** is never touched.

A skip does not fail the reconcile. The operator logs it once per process, with the reason and the field managers recorded on the object:

```text
Skipping resource this instance cannot prove it applied; leaving it in place
```

The proof guards against inherited and copied labels. It does not guard against a writer that deliberately applies as the `template-operator` field manager.

## Where the operator looks: `status.trackedResources`

`status.trackedResources` records each kind a `TemplateInstance` rendered, together with the namespace it rendered into:

```yaml
status:
  trackedResources:
    - apiVersion: v1
      kind: ConfigMap
      namespace: team-a
    - apiVersion: rbac.authorization.k8s.io/v1
      kind: ClusterRole          # cluster-scoped: no namespace
```

To discover what an instance owns, the operator sends one label-filtered list per entry. For a namespaced kind it therefore needs `list` only in the namespaces of those entries, not cluster-wide, and a namespaced `Role` is enough.

- An entry is written **before** the apply, in a status update of its own. Discovery still finds the resources if the status update after the apply fails.
- An entry is removed once the instance renders nothing there and a list returns no object with its label. A list that fails keeps the entry.
- A list that fails in a deleted or terminating namespace counts as empty, because the operator's `Role`s are deleted with the namespace.
- The price is the number of requests: one list per entry on each full reconcile. An instance that renders 3 kinds into 200 namespaces sends 600 lists. A frozen `off` instance sends none.

## Updating a Template: orphan cleanup

When a `Template`'s render output shrinks or its resource names change, resources that were rendered last time but not this time become orphans. On every full reconcile, the operator:

1. Validates the new render with a server-side dry run. If validation fails, the previous `status.renderedResources` is preserved unchanged and the reconcile is retried later, so nothing is lost mid-update.
1. Applies the new resources. If an apply fails, nothing is cleaned up in that pass, and `status.renderedResources` keeps both the earlier resources and the ones that were applied.
1. After a fully successful apply, discovers the resources it owns via the `instance-uid` label (one list per entry in `status.trackedResources`), adds the previous `status.renderedResources`, computes the difference against the new render, and disposes of the orphans.

An orphan is deleted, unless its [deletion policy](#deletion-policy) says to keep it. A disposal that fails keeps its entry in `status.renderedResources`, marked `status: Failed`; the instance reports `Ready=False, Reason=DisposalFailed`, and the operator retries every 30 seconds. See [Orphan resource handling](../how-to-guides/orphan-resource-handling.md) for the full failure-mode catalog.

A frozen `sync.mode: off` instance does no full reconcile, so it cleans up nothing until the mode changes.

## Deletion policy

By default, the operator deletes a rendered resource when it stops managing it — because the `TemplateInstance` was deleted, or because a new render no longer emits the resource. Annotate a rendered resource to keep it instead:

```yaml
metadata:
  annotations:
    templates.v2.stakater.com/deletion-policy: Orphan
```

| Value | Behaviour |
|-------|-----------|
| `Delete` | Delete the resource. The default, and what happens with no annotation. |
| `Orphan` | Keep the resource. The operator releases it and stops managing it. |

The annotation goes on the **rendered resource**, in the template body, not on the `Template` or the `TemplateInstance`. Values are case-sensitive. Any other value (`orphan`, `Retain`, `true`) is rejected: the `TemplateInstance` reports `Applied=False, Reason=InvalidDeletionPolicy`, and nothing is written, so resources from an earlier render are left untouched.

Helm's own annotation, `helm.sh/resource-policy: keep`, is honoured as an alias for `Orphan`. A chart that marks a resource as precious keeps it under the operator as it did under Helm. When both annotations are present, the operator's own annotation wins.

### What "released" means

An `Orphan` resource stays fully managed — labelled, updated, drift-checked — right up until the operator lets go. At that point the operator removes every trace of itself in one update: the `instance-ref` and `deletion-policy` annotations and the four ownership labels. What remains is an ordinary object. It can be deleted with a plain `kubectl delete`, also under `sync.mode: strict`.

- **Reversible.** Remove the annotation from the template, and the resource is deleted again at the next disposal. An instance that is frozen under `sync.mode: off` does not apply the template change, so remove the annotation from the live object instead.
- **Re-adopted on return.** Render the same object again and the operator resumes managing it, also after the `TemplateInstance` is deleted and created again.
- **Not immortal.** `Orphan` means the operator will not delete the resource. It does not stop namespace deletion, CRD removal, owner-reference garbage collection, or a user's own `kubectl delete`.

The operator reads the policy from the **live** object at the moment it disposes of it. If that value is not readable — usually a hand edit — the operator neither deletes nor releases the resource. The instance reports `DisposalFailed` (or `DeletionBlocked` when the instance itself is being deleted), naming the object. Correct the annotation and the retry proceeds.

See [Keeping resources when a TemplateInstance is deleted](../how-to-guides/keeping-resources-on-delete.md) for examples.

## A rendered resource deleted by hand

Because rendered resources carry no finalizer, a manual delete completes at once. What happens next depends on the [sync mode](./sync.md):

| Mode | Result |
|------|--------|
| `off` | The resource stays deleted. |
| `revert` | The operator notices the absence and creates the resource again. |
| `strict` | The admission webhook rejects the delete. |

## Resource adoption

Adoption is the process of taking an existing in-cluster resource under operator management. It happens at apply time, by identity: if a `Template` renders a resource whose `apiVersion`/`kind`/`namespace`/`name` matches an object that already exists, the operator applies over it and manages it from then on. This is also the migration path for moving an existing resource under operator management without deleting and re-creating it.

Nothing has to be prepared on the object. Putting the operator's labels or its `instance-ref` annotation on an object by hand does **not** adopt it; see [Ownership is proven, not assumed](#ownership-is-proven-not-assumed).

!!! warning "Name collisions silently take over existing resources"
    The operator applies rendered resources with server-side apply and `ForceOwnership=true`. If a `Template` renders a resource whose `apiVersion`/`kind`/`namespace`/`name` matches an existing in-cluster resource, even one the operator did not create, the existing resource is silently adopted in place.

What "adopted in place" means:

- The resource's UID and `creationTimestamp` are preserved (it is mutated, not recreated).
- The operator stamps it with the ownership labels and the `instance-ref` annotation.
- Fields written by the template are taken over from whatever field manager owned them previously.
- Deleting the `TemplateInstance` will cascade-delete the adopted resource, even though the operator never created it. Set the [deletion policy](#deletion-policy) to `Orphan` on the rendered resource to keep it.

Mitigation:

- Treat the rendered name set as a global namespace within each target namespace. A typo or a Template that reuses a common name (`config`, `app`, `tls`) can silently capture an unrelated resource.
- Use a naming convention that includes the `TemplateInstance` name (for example `{{ .instance.name }}-config`) so collisions are accidental rather than routine.
- Before applying a new `Template`, verify no resources of the same `apiVersion`/`kind`/`name`/`namespace` already exist in the consumer namespace.

See also [Security model](./security.md) for the broader trust boundaries.

## TemplateInstance deletion

When a `TemplateInstance` enters terminating state, the operator discovers every resource it owns via the `instance-uid` label, adds the resources in `status.renderedResources`, and disposes of each one according to its [deletion policy](#deletion-policy). It then removes its own finalizer. The label-based discovery makes deletion safe even if `status.renderedResources` is empty or stale.

Every resource is attempted, even after one fails, so that a single failure cannot hold back all the others. If a disposal fails, the instance keeps its finalizer and reports why:

```yaml
status:
  phase: Failed
  conditions:
    - type: Ready
      status: "False"
      reason: DeletionBlocked
      message: "Cannot finish deletion, retrying: ..."
```

The operator retries until the cleanup succeeds. A rendered object that is already being deleted, and that another controller's finalizer still holds, does not block the instance: the operator lets go of it and moves on.

## Inspecting failed cleanups

A `TemplateInstance` whose orphan deletion is retrying reports:

```yaml
status:
  phase: Failed
  conditions:
    - type: Ready
      status: "False"
      reason: DisposalFailed
  renderedResources:
    - apiVersion: v1
      kind: ConfigMap
      name: leftover-config
      namespace: team-a
      status: Failed
    - apiVersion: v1
      kind: ConfigMap
      name: current-config
      namespace: team-a
```

Entries with `status: Failed` are scheduled for retry on the next reconcile, and the instance stays `Failed` until the retry succeeds. An empty `status` indicates a successfully-applied resource. `Applied` stays `True` in this state: the apply succeeded, only the cleanup did not.

## Resources rendered by v0.0.8 or earlier

Operator releases up to v0.0.8 left two traces that the current operator does not create. A cluster that ran such a release still holds them. The operator handles both on its own, with the exceptions listed here.

**A finalizer on rendered resources.** Releases up to v0.0.8 put `templates.v2.stakater.com/template-instance-resource` on every rendered object. That finalizer held an object that someone deleted by hand in `Terminating`, and the object was never created again. The current operator does not add the finalizer. It removes it from every object that still carries it, on the first reconcile of the owning instance and in every sync mode.

- An instance that v0.0.8 applied has no `status.firstAppliedAt`. Under `sync.mode: off` it therefore gets one full apply before it [freezes](./sync.md#off-create-once-then-frozen), and that apply removes the finalizer.
- An object that was deleted by hand and is still in `Terminating` at that point finishes its delete and is created again once, under `off` too. Delete it again afterwards and it stays deleted.
- Under `revert` and `strict`, the drift check cannot see the finalizer when `sync.ignoreFields` covers `metadata.finalizers`. Remove that entry; nothing needs it.

**Tracked kinds without a namespace.** Releases up to v0.0.8 recorded only the kinds an instance rendered, in `status.trackedGVKs`. The current CRD does not have that field, and [`status.trackedResources`](#where-the-operator-looks-statustrackedresources) is filled at the instance's next apply. Until then, and when the instance is deleted first, the operator knows only the resources in `status.renderedResources`. A resource that v0.0.8 applied without recording it there is left in place.

Both need the current CRDs on the cluster; see [Upgrading](../installation/kubernetes.md#upgrading).

## See also

- [Status](./status.md) for what every status field means.
- [Orphan resource handling](../how-to-guides/orphan-resource-handling.md) for the full failure-mode catalog.
- [Keeping resources when a TemplateInstance is deleted](../how-to-guides/keeping-resources-on-delete.md) for the deletion policy in practice.
- [API reference: `ResourceReference`](../reference/api.md#resourcereference) and [`TemplateInstanceStatus`](../reference/api.md#templateinstancestatus).
