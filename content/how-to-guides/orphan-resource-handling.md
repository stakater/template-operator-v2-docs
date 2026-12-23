# Orphan Resource Handling

Examples of how the operator handles resources that were rendered last time but not this time. For the cleanup model, ownership metadata, and how failed cleanups are retried, see [Lifecycle](../concepts/lifecycle.md).

## Scenario 1: Bill shrinks a Template

Bill's `Template` originally renders a `Deployment`, a `Service`, and a `ConfigMap`. Anna's `TemplateInstance` has applied all three to `team-a`.

Bill updates the `Template` to drop the `ConfigMap`. With `sync.mode: revert` or `strict`, on the next reconcile of Anna's `TemplateInstance`, the operator applies the two surviving resources and deletes the now-orphaned `ConfigMap`. Anna does not have to do anything.

Under the default `sync.mode: off`, the instance is frozen after its first clean apply, so the `ConfigMap` stays until the mode changes.

## Scenario 2: a bad Template update is rejected without losing resources

If Bill ships a `Template` update whose new render is invalid (broken manifest, unknown CRD, schema error), the operator detects the problem before applying anything. The previously-rendered resources stay in place untouched, and the `TemplateInstance` reports `Phase=Failed` with a condition explaining the issue.

```yaml
status:
  phase: Failed
  conditions:
    - type: Applied
      status: "False"
      reason: ApplyFailed
      message: "Dry-run failed: ..."
```

Once Bill fixes the `Template`, the next reconcile applies the corrected output and cleans up any orphans normally.

## Scenario 3: Anna sees a Failed cleanup in status

If the operator can't delete an orphan, for example because another controller's webhook blocks the delete, the orphan is retained in `status.renderedResources` with `status: Failed`:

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

The operator retries deletion on the next reconcile. Anna investigates the obstacle that is blocking the delete (a rejecting webhook from another operator, or a finalizer set by another controller). Once the obstacle is removed, the orphan is cleaned up automatically.

## Scenario 4: deleting a TemplateInstance

Anna deletes her `TemplateInstance`:

```bash
kubectl delete templateinstance app -n team-a
```

Every resource the `TemplateInstance` rendered is removed from the cluster before the `TemplateInstance` itself is finalized. No manual cleanup is required.

If a resource cannot be removed, the instance stays in `Terminating` and says why:

```yaml
status:
  phase: Failed
  conditions:
    - type: Ready
      status: "False"
      reason: DeletionBlocked
      message: "Cannot finish deletion, retrying: ..."
```

The operator keeps trying, and it attempts every resource on each try, so one blocked resource does not hold back the others.

## Scenario 5: a resource that must survive

Bill does not want the `PersistentVolumeClaim` to be deleted with the rest. He annotates it in the template with the deletion policy `Orphan`. When the `Template` stops rendering it, or when Anna deletes her `TemplateInstance`, the operator releases the claim and leaves it in the cluster as an ordinary object. See [Keeping resources on delete](./keeping-resources-on-delete.md).

## Scenario 6: an object that only looks like an orphan

Some controllers copy the labels of a rendered object onto the objects they create from it. Such a copy carries the operator's `instance-uid` label, but the operator did not apply it. The operator checks the API server's record of who applied the object, finds no proof, and leaves the object alone. It logs the decision once:

```text
Skipping resource this instance cannot prove it applied; leaving it in place
```

Nothing has to be done. The same rule protects an object that someone labelled by hand. See [Ownership is proven, not assumed](../concepts/lifecycle.md#ownership-is-proven-not-assumed).

## See also

- [Lifecycle](../concepts/lifecycle.md) for the cleanup model and ownership metadata.
- [Status](../concepts/status.md) for the meaning of `status.renderedResources[].status` and `status.trackedResources`.
- [API reference: `ResourceReference`](../reference/api.md#resourcereference).
