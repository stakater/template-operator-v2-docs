# Outputs

`Template.spec.outputs` declares named extractions from the resources a `TemplateInstance` renders, surfaced on `TemplateInstance.status.outputs`. It lets a consumer read back a value the rendered resource only gets at runtime — an allocated IP, a downstream controller's status, a generated name — without querying those resources directly.

## Each output chooses one iteration mode

Every entry in `outputs[]` has a `name` (the parent identifier, unique across `outputs[]`) and exactly one iteration mode, chosen by which fields are set:

| Mode | Fields set | What it extracts |
|------|------------|------------------|
| Single | `from` only | one rendered resource |
| All of a kind | `fromAll` only | every rendered resource matching the GVK |
| Array within one | `from` + `forEach` | each object in an array inside one rendered resource |

Each mode then lists one or more `fields` to pull out.

## Fields

```yaml
outputs:
  - name: service
    from:
      apiVersion: v1
      kind: Service
      name: "{.parameters.name}"       # JSONPath template over the Template context
    fields:
      - name: clusterIP                 # the OUTER key under status.outputs
        jsonPath: "{.spec.clusterIP}"
```

- `fields[].name` is the **outer key** under `status.outputs`. It must be unique across the flattened set of every `fields[].name` in the `Template`; a `Template` that repeats one is marked `Invalid`.
- `fields[].jsonPath` is a single JSONPath query wrapped in `{...}`. A scalar result is stored as-is; an array or object result is JSON-encoded — `"{.status.loadBalancer.ingress[*].ip}"` becomes `'["10.0.0.1","10.0.0.2"]'`.
- Output names and field names start with a letter and contain only letters and digits.

The result lands at `status.outputs.<field-name>.<key>`, where `keyTemplate` renders the key. The output `name` does not appear in status.

A query that can match several elements (it contains `*`, `..`, or a `[?(...)]` filter) always produces a JSON list, and `[]` when nothing matches yet. A query for one value that is not there yet leaves the field unresolved until the value appears.

## `from`: a single resource

`from` selects one rendered resource by GVK and `name` (a JSONPath template evaluated against the Template context — `{"parameters": {...}, "instance": {name, namespace, labels}}`). `namespace` is also a JSONPath template and defaults to the `TemplateInstance`'s namespace; it is ignored for cluster-scoped kinds. The named resource must exist in `status.renderedResources` at extraction time: an output can only read what the instance itself rendered.

## `fromAll`: every resource of a kind

`fromAll` iterates every rendered resource matching the GVK, and `keyTemplate` renders the inner map key so each resource gets its own entry:

```yaml
outputs:
  - name: deployments
    fromAll:
      apiVersion: apps/v1
      kind: Deployment
    keyTemplate: "{.metadata.namespace}/{.metadata.name}"
    fields:
      - name: available
        jsonPath: "{.status.availableReplicas}"
```

gives:

```yaml
status:
  outputs:
    available:
      team-a/web: "3"
      team-a/worker: "1"
```

`keyTemplate` is optional for `fromAll` (it defaults to `{.metadata.namespace}/{.metadata.name}` for namespaced kinds and `{.metadata.name}` for cluster-scoped), and optional for single mode (defaults to `{.metadata.name}`).

`fromAll.namespace` is optional. When omitted, the output covers every namespace the instance rendered into. When the instance rendered no resource of the kind, the output has no entries; that is not a failure.

This is the pattern a provider uses to answer "is every rendered resource healthy?" from one object — for example aggregating the status of child resources a parent `TemplateInstance` emits.

## `forEach`: an array inside one resource

`from` + `forEach` iterates an array **of objects** inside the resource named by `from`. `forEach` is a JSONPath query wrapped in `{...}`, and `keyTemplate` (required here) builds each entry's key — `{.__index}` (the zero-based position) is available to it alongside the object's own fields.

```yaml
outputs:
  - name: ports
    from:
      apiVersion: v1
      kind: Service
      name: "{.parameters.name}"
    forEach: "{.spec.ports[*]}"
    keyTemplate: "{.name}"
    fields:
      - name: targetPort
        jsonPath: "{.targetPort}"
```

gives:

```yaml
status:
  outputs:
    targetPort:
      http: "8080"
      metrics: "9090"
```

An empty array is a valid result: the output has no entries. An array whose elements are not objects fails the output.

## How outputs stay current

Outputs read the **live** state of the rendered resources, with the operator's own service account.

- Under `sync.mode: off`, the operator watches the kinds that outputs read from, in the namespaces it rendered them into. A change to a source, such as a `Service` that gets its `LoadBalancer` address, refreshes `status.outputs`. This continues while the instance is [frozen](./sync.md#what-a-frozen-instance-still-does).
- Under `revert` and `strict`, the drift watch already observes every rendered resource and does the same job.
- While a field is waiting for a value, the operator also checks again every 30 seconds.

`status.outputsObservedAt` is the time the output **values** last changed. It does not move when a check finds the same values, so it is not a liveness signal.

## The `OutputsResolved` condition

Resolution is reported on the `TemplateInstance`'s `OutputsResolved` condition. It never changes `Ready` or the phase: a field that does not resolve is reported here, and the instance stays healthy.

| Status | Reason | Meaning |
|--------|--------|---------|
| `True` | `OutputsResolved` | Every field resolved. |
| `False` | `OutputResolutionFailed` | At least one field did not resolve. The message counts the resolved fields and gives the cause for each failed one. |
| `False` | `OutputsWatchFailed` | The watch on the source kinds could not be set up. The values may be correct, but they will not refresh on their own. The operator retries. |

A field fails in one of two ways:

| Kind of failure | Examples | What the operator does |
|-----------------|----------|------------------------|
| The value may still appear | The JSONPath for one value matches nothing yet; the source is briefly not found. | Keeps the previous value of the field, and checks again every 30 seconds. |
| The `Template` or the install must change | A malformed JSONPath; a source that is not in `status.renderedResources`; two sources that produce the same key; the operator lacks RBAC to read the kind; the kind is not installed. | Does not keep earlier values for the field, and waits for a change. |

A frozen `sync.mode: off` instance has one more requirement for templated source names; see [Sync](./sync.md#limitation-templated-output-sources-need-exposeinstatus).

## Limits

Outputs are for small facts, such as addresses, names, and counts. The following limits protect the `TemplateInstance` object:

| Limit | Value | When exceeded |
|-------|-------|---------------|
| Outputs per `Template` | 50 | Rejected at admission. |
| Fields per output | 50 | Rejected at admission. |
| Entries per field | 50 | The extra entries are dropped, and the field is reported as failed. |
| Size of one value | 4096 bytes | The value is left out, not truncated, and the field is reported as failed. Narrow the JSONPath. |
| Size of all outputs | 1 MiB | The previous values are kept, and the condition reports that the outputs were not updated. |

## `Kind: Secret` is refused

A `Secret` may not be an output source — `from.kind: Secret` and `fromAll.kind: Secret` are refused at admission, so a `Secret`'s contents cannot be copied into status. Resolve secret material through [`valueFrom.secretKeyRef`](./parameters.md) instead, and never with `exposeInStatus`.

## See also

- [Surfacing status with outputs](../how-to-guides/surfacing-status-with-outputs.md) for worked examples.
- [Status](./status.md) for where outputs appear and the `OutputsResolved` condition.
- [Parameters](./parameters.md) for the Template context that `name`/`namespace` templates evaluate against.
- [API reference: `TemplateSpec`](../reference/api.md#templatespec).
