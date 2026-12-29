# Distributing a ConfigMap

A `TemplateInstance` can **read one resource and copy it into many** — and because the source is watched, every copy updates when the source changes. The worked example is a CA bundle distributed to every workload namespace, but the mechanism suits any cluster-wide value.

## Scenario

Bill maintains a CA bundle in a `ConfigMap` `ca-bundle` in the `provider` namespace, and wants a read-only copy named `trusted-ca` in every namespace labelled `team`. Rotating the bundle should update every copy.

## The Template

Two parameters: the source (GET mode — a named `objectFieldRef`) and the target namespaces (LIST mode). Both are watched, so a change to either re-renders.

```yaml
apiVersion: templates.v2.stakater.com/v2alpha1
kind: Template
metadata:
  name: distribute-ca
  namespace: provider
spec:
  parameters:
    - name: caBundle
      required: true
    - name: namespaces
      type: array
      required: true
  gotemplate: |
    {{- range $name := .parameters.namespaces }}
    ---
    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: trusted-ca
      namespace: {{ $name }}
    data:
      ca.crt: {{ $.parameters.caBundle | quote }}
    {{- end }}
  sync:
    mode: revert     # a hand-edit of a copy converges back to the source
```

```yaml
apiVersion: templates.v2.stakater.com/v2alpha1
kind: TemplateInstance
metadata:
  name: distribute-ca
  namespace: provider
spec:
  templateRef:
    name: distribute-ca
    namespace: provider
  parameters:
    - name: caBundle
      valueFrom:
        objectFieldRef:
          apiVersion: v1
          kind: ConfigMap
          name: ca-bundle            # named -> GET mode
          namespace: provider
          jsonPath: .data.ca\.crt
    - name: namespaces
      valueFrom:
        objectFieldRef:
          apiVersion: v1
          kind: Namespace
          labelSelector:             # no name -> LIST mode, filtered by label
            matchExpressions:
              - key: team
                operator: Exists
          jsonPath: .items[*].metadata.name
```

Inside `range`, `.` is the current item, so the template reads the bundle through `$.parameters`. A namespace that is being deleted is left out of the LIST, so its copy is removed and the namespace can finish its deletion.

Update `ca-bundle` and every `trusted-ca` copy is re-rendered on the next reconcile. A copy that someone deletes by hand is created again, because the `Template` uses `sync.mode: revert`.

## Reading the source with less privilege

Both reads in this example use the operator's own service account, so the operator needs `get`, `list`, and `watch` on `configmaps` in `provider` and on `namespaces`. To limit what a `TemplateInstance` can read, give it a `ServiceAccount` of its own; see [Reading parameters as a tenant ServiceAccount](./reading-parameters-as-a-serviceaccount.md).

!!! warning "Don't copy Secret material into ConfigMaps"
    This copies a public CA bundle. Never read a `Secret` and render its contents into a `ConfigMap` (or into `status` — see [outputs](../concepts/outputs.md)); that exposes it. For private key material, deliver it where it is needed with a dedicated mechanism rather than fanning it out. A `Secret` is also refused as an output source.

## See also

- [Rendering to many namespaces](./rendering-to-many-namespaces.md) for the fan-out half of this pattern.
- [Parameters: `objectFieldRef` GET vs LIST](../concepts/parameters.md#objectfieldref-get-vs-list) and [`valueFrom.secretKeyRef`](../concepts/parameters.md) for reading secret values safely at render time.
