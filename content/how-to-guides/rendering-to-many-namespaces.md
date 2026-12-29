# Rendering to Many Namespaces

One `TemplateInstance` can render a resource into **every** namespace that matches a rule, and keep the set correct as namespaces come and go. This is the fan-out pattern: a single provider object, N rendered resources, reconciled on change.

## Scenario

Bill wants a `ConfigMap` called `cluster-info` in every namespace labelled `team`, and a new `team` namespace should get one automatically.

## 1. Declare the namespaces as a parameter

The `Template` takes the list of namespaces as a parameter and renders one `ConfigMap` for each entry:

```yaml
apiVersion: templates.v2.stakater.com/v2alpha1
kind: Template
metadata:
  name: cluster-info
  namespace: provider
spec:
  parameters:
    - name: namespaces
      type: array
      required: true
  gotemplate: |
    {{- range $ns := .parameters.namespaces }}
    ---
    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: cluster-info
      namespace: {{ $ns.metadata.name }}
    data:
      cluster: production
      team: {{ index $ns.metadata.labels "team" | quote }}
    {{- end }}
  sync:
    mode: revert
```

`sync.mode: revert` matters. Under the default `off`, the instance freezes after its first clean apply and no longer follows the cluster; see [Sync](../concepts/sync.md).

## 2. Bind it, selecting the namespaces by label

A parameter resolved from an [`objectFieldRef`](../concepts/parameters.md#objectfieldref-get-vs-list) with **no `name`** runs in LIST mode: the operator lists the GVK, passes the list to the template, and **watches** it — so adding or removing a namespace re-renders the instance. A `labelSelector` keeps only the namespaces that carry the `team` label:

```yaml
apiVersion: templates.v2.stakater.com/v2alpha1
kind: TemplateInstance
metadata:
  name: cluster-info
  namespace: provider
spec:
  templateRef:
    name: cluster-info
    namespace: provider
  parameters:
    - name: namespaces
      valueFrom:
        objectFieldRef:
          apiVersion: v1
          kind: Namespace
          labelSelector:             # no name -> LIST mode
            matchExpressions:
              - key: team
                operator: Exists
          jsonPath: .items           # every selected Namespace, as an object
```

Because the selector guarantees the `team` label, the template can read it without a guard. If the template needs only the names, use `jsonPath: .items[*].metadata.name` and range over plain strings.

## 3. Watch it track the cluster

```bash
kubectl label namespace team-a team=a
kubectl label namespace team-b team=b
kubectl get configmap -A -l templates.v2.stakater.com/instance=cluster-info   # one per labelled namespace

kubectl create namespace team-c && kubectl label namespace team-c team=c
kubectl get configmap cluster-info -n team-c # appears without touching the TemplateInstance

kubectl label namespace team-c team-
kubectl get configmap cluster-info -n team-c # gone again
```

## What happens at the edges

| Situation | Result |
|-----------|--------|
| A namespace gains the label | The instance renders into it. |
| A namespace loses the label | The instance removes what it rendered there. |
| No namespace matches | The list is empty, and the instance removes everything it rendered. A selector with a typo does this too. |
| A matched namespace is being deleted | The LIST leaves it out, and the instance removes what it rendered there, so the namespace can finish its deletion. |

## Filtering in the template

A label selector covers most rules. For a rule it cannot express, list every `Namespace` and decide in the template:

```yaml
  gotemplate: |
    {{- range $ns := .parameters.namespaces }}
    {{- $labels := default dict (index $ns.metadata "labels") }}
    {{- if and (hasKey $labels "team") (ne (get $labels "tier") "sandbox") }}
    ---
    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: cluster-info
      namespace: {{ $ns.metadata.name }}
    data:
      cluster: production
      team: {{ index $labels "team" | quote }}
    {{- end }}
    {{- end }}
```

```yaml
  parameters:
    - name: namespaces
      valueFrom:
        objectFieldRef:
          apiVersion: v1
          kind: Namespace
          jsonPath: .items        # no name, no selector -> every Namespace
```

Reading optional keys defensively matters here — see [missing keys are an error](../concepts/gotemplate.md#missing-keys-are-an-error).

The template does not have to skip namespaces that are being deleted. The LIST leaves them out by itself.

## RBAC and scope

The rendered `ConfigMap`s carry an explicit `metadata.namespace`, so the operator writes them into those namespaces — the operator's service account needs `configmaps` write there, and the write is not limited by `targetNamespaces`. Review [Security → where rendered resources land](../concepts/security.md#where-rendered-resources-land) before fanning out across namespaces you do not control.

To find what the instance owns, the operator lists `ConfigMap`s in each namespace it rendered into: one request per namespace on every reconcile. Keep that in mind for a fan-out across hundreds of namespaces; see [Lifecycle](../concepts/lifecycle.md#where-the-operator-looks-statustrackedresources).

## See also

- [Composing TemplateInstances](./composing-templateinstances.md) when each item needs its own status and failure isolation.
- [Parameters: choosing what a LIST reads](../concepts/parameters.md#choosing-what-a-list-reads).
