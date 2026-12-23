# Composing TemplateInstances

A `Template` can render **`TemplateInstance`s** — a parent that fans out to one child instance per item, where each child renders the real resources. This is the pattern platform integrations are built on: it gives every item its own status, isolates failures, and keeps the watch count flat. A parent of this kind is often called a **factory**, and it does the job of the v1 `ClusterTemplateInstance`.

## When to reach for it

[Rendering to many namespaces](./rendering-to-many-namespaces.md) emits the target resources directly from one instance. Prefer **composition** instead when you want, per item:

- **its own status** — each child `TemplateInstance` reports its own conditions, so you can see which item failed;
- **failure isolation** — a malformed render for one item fails only that child, not the whole fan-out;
- **a bounded, shared watch** — the parent holds one cluster-wide watch regardless of how many children it emits.

## The two Templates

The **child** renders the actual resource for one item, from parameters:

```yaml
apiVersion: templates.v2.stakater.com/v2alpha1
kind: Template
metadata:
  name: namespace-quota-child
  namespace: provider
spec:
  parameters:
    - name: namespace
      required: true
  gotemplate: |
    apiVersion: v1
    kind: ResourceQuota
    metadata:
      name: default-quota
      namespace: {{ .parameters.namespace }}
    spec:
      hard:
        pods: "20"
  sync:
    mode: strict
```

The **parent** takes a list of namespace names and emits one child `TemplateInstance` per name. Child instances live in the `provider` namespace; the child `Template`'s default [`targetNamespaces`](../concepts/target-namespaces.md) (its own namespace) already allows that.

```yaml
apiVersion: templates.v2.stakater.com/v2alpha1
kind: Template
metadata:
  name: namespace-quota-parent
  namespace: provider
spec:
  parameters:
    - name: namespaces
      type: array
      required: true
  gotemplate: |
    {{- range $name := .parameters.namespaces }}
    ---
    apiVersion: templates.v2.stakater.com/v2alpha1
    kind: TemplateInstance
    metadata:
      name: quota-{{ $name }}
      namespace: provider
    spec:
      templateRef:
        name: namespace-quota-child
        namespace: provider
      parameters:
        - name: namespace
          value: {{ $name | quote }}
    {{- end }}
  outputs:
    - name: children
      fromAll:
        apiVersion: templates.v2.stakater.com/v2alpha1
        kind: TemplateInstance
        namespace: provider
      keyTemplate: "{.metadata.name}"
      fields:
        - name: ready
          jsonPath: "{.status.conditions[?(@.type=='Ready')].status}"
  sync:
    mode: revert
```

The parent needs `sync.mode: revert` or `strict`. Under the default `off` it freezes after its first clean apply and no longer follows label changes.

## Bind the parent

The parent's instance selects the namespaces by label and passes their names:

```yaml
apiVersion: templates.v2.stakater.com/v2alpha1
kind: TemplateInstance
metadata:
  name: namespace-quota-parent
  namespace: provider
spec:
  templateRef:
    name: namespace-quota-parent
    namespace: provider
  parameters:
    - name: namespaces
      valueFrom:
        objectFieldRef:
          apiVersion: v1
          kind: Namespace
          labelSelector:
            matchExpressions:
              - key: team
                operator: Exists
          jsonPath: .items[*].metadata.name
```

The operator creates a child `TemplateInstance` per `team` namespace, each of which renders its `ResourceQuota`.

| Situation | Result |
|-----------|--------|
| A namespace gains the label | The parent adds its child. |
| A namespace loses the label | The parent removes its child, and the child removes its `ResourceQuota`. |
| No namespace matches | The list is empty, and the parent removes every child. A selector with a typo does this too. |
| A matched namespace is being deleted | The LIST leaves it out, and the parent removes its child. The `strict` child therefore does not block the namespace deletion. |

For a rule that a label selector cannot express, list every `Namespace` and filter in the parent's template, as described in [the fan-out guide](./rendering-to-many-namespaces.md#filtering-in-the-template).

## One place to read health

The parent's [`outputs`](../concepts/outputs.md) aggregate every child's `Ready` condition, so a single object answers "is every item reconciled?":

```bash
kubectl get templateinstance namespace-quota-parent -n provider \
  -o jsonpath='{.status.outputs.ready}' | jq .
# { "quota-team-a": "[\"True\"]", "quota-team-b": "[\"True\"]" }
```

The `[?(...)]` filter is a list query, so each value is a JSON-encoded list.

## Where the children live

This guide keeps every child in the `provider` namespace, so tenants do not see them and the child `Template` needs no `targetNamespaces`. The other option is to put each child **into the namespace it serves** (`namespace: {{ $name }}` on the rendered `TemplateInstance`). The tenant can then read the child's status, and deleting the namespace takes the child with it. For that layout the child `Template` must allow those namespaces through [`targetNamespaces`](../concepts/target-namespaces.md), and each child can drop its `namespace` parameter and render into its own namespace by default.

## Naming

A child's name is composed from the item (`quota-<namespace>`). Choose a prefix the parent's own name can never take, so a crafted item value cannot produce a child that collides with the parent instance.

## See also

- [Rendering to many namespaces](./rendering-to-many-namespaces.md) — the simpler, direct fan-out.
- [Outputs](../concepts/outputs.md) — aggregating child status with `fromAll`.
- [Lifecycle](../concepts/lifecycle.md) — how the operator cleans up children when the parent stops emitting them.
