# Keeping Resources on Delete

By default, the operator deletes a rendered resource when it stops managing it: when the `TemplateInstance` is deleted, or when a new render no longer contains the resource. The deletion policy keeps a resource instead. For the model, see [Lifecycle](../concepts/lifecycle.md#deletion-policy).

## Scenario 1: keep one resource, delete the rest

Bill's `Template` renders two `ConfigMap`s. One holds data that must survive the `TemplateInstance`; the other is disposable.

```yaml
apiVersion: templates.v2.stakater.com/v2alpha1
kind: Template
metadata:
  name: retain-demo
  namespace: provider
spec:
  targetNamespaces:
    explicit:
      allow:
        literal:
          - team-a
  parameters:
    - name: message
      type: string
      value: hello
  gotemplate: |
    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: keep-me
      annotations:
        templates.v2.stakater.com/deletion-policy: Orphan
    data:
      message: {{ .parameters.message | quote }}
    ---
    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: delete-me
    data:
      message: {{ .parameters.message | quote }}
---
apiVersion: templates.v2.stakater.com/v2alpha1
kind: TemplateInstance
metadata:
  name: retain-demo
  namespace: team-a
spec:
  templateRef:
    name: retain-demo
    namespace: provider
```

The annotation goes on the **rendered resource**, inside the template body. It has no effect on the `Template` or on the `TemplateInstance`.

Delete the instance and compare:

```bash
kubectl -n team-a delete templateinstance retain-demo
kubectl -n team-a get configmap keep-me delete-me
```

`keep-me` survives and `delete-me` is gone. `keep-me` is now an ordinary `ConfigMap`: the operator removed its ownership labels and its `instance-ref` and `deletion-policy` annotations. A plain `kubectl delete configmap keep-me` works, also when the `Template` uses `sync.mode: strict`.

## Scenario 2: let the consumer choose

A `TemplateInstance` cannot edit the rendered YAML, so Bill exposes the policy as a parameter:

```yaml
# Template
spec:
  parameters:
    - name: deletionPolicy
      type: string
      value: Delete                  # the author's default
  gotemplate: |
    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: my-config
      annotations:
        templates.v2.stakater.com/deletion-policy: {{ .parameters.deletionPolicy | quote }}
    data:
      k: v
```

```yaml
# TemplateInstance
spec:
  parameters:
    - name: deletionPolicy
      value: Orphan                  # the consumer's override
```

To pin the policy, set `disableOverride: true` on the `Template` parameter.

## Scenario 3: a Helm chart that already marks resources

Many charts annotate a precious resource, such as a `PersistentVolumeClaim`, with `helm.sh/resource-policy: keep`. The operator honours that annotation as an alias for `Orphan`, so such a chart needs no change:

```yaml
metadata:
  annotations:
    helm.sh/resource-policy: keep
```

When a resource carries both annotations, the operator's own `deletion-policy` wins. To delete a resource that a chart marks `keep`, add `templates.v2.stakater.com/deletion-policy: Delete` to it through the chart's values, where the chart allows extra annotations.

## A value that is not valid

The values are `Delete` and `Orphan`, and they are case-sensitive. Any other value, such as `orphan`, `Retain`, or `true`, is rejected before anything is written:

```yaml
status:
  phase: Failed
  conditions:
    - type: Applied
      status: "False"
      reason: InvalidDeletionPolicy
      message: 'ConfigMap team-a/my-config: unknown deletion policy "Retain" (must be Delete or Orphan)'
    - type: Ready
      status: "False"
      reason: InvalidDeletionPolicy
```

Resources from an earlier successful render stay as they were. Correct the value; the operator tries again every 30 seconds. When a `gotemplate` `Template` has a literal default for every parameter, the `Template` itself already reports the mistake, with `DryRunRendered=False`.

## Things to know

- **An `Orphan` resource is still managed** until the operator lets go: it is labelled, updated, and drift-checked like any other rendered resource.
- **The policy also applies to orphans.** If a `Template` update stops rendering an `Orphan` resource, the operator releases it; it does not delete it.
- **The policy is read from the live object** at the moment the operator disposes of it. Under `sync.mode: revert` and `strict`, a change of the annotation in the template always reaches the object, even when `metadata.annotations` is in `ignoreFields`. Under `sync.mode: off`, a frozen instance applies no template change; set the policy before the first apply.
- **It is reversible.** Remove the annotation from the template, and the resource is deleted again at the next disposal.
- **The operator takes the resource back** if the same object is rendered again, also after the `TemplateInstance` is deleted and created again.
- **`Orphan` is not a lock.** It does not stop namespace deletion, CRD removal, owner-reference garbage collection, or a user's own `kubectl delete`.
- It works the same for gotemplate and Helm sources.

To find what is currently retained in a cluster, search for the annotation. A released resource no longer carries it.

## See also

- [Lifecycle](../concepts/lifecycle.md#deletion-policy) for the model and what "released" means.
- [Orphan resource handling](./orphan-resource-handling.md) for how resources that are no longer rendered are cleaned up.
