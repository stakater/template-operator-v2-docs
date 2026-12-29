# Key Features

## Two template engines

A `Template` exposes exactly one of two engines, enforced by an API-level validation rule (`has(self.gotemplate) != has(self.helm)`).

### Go template

`spec.gotemplate` is a string parsed with Go's [`text/template`](https://pkg.go.dev/text/template) plus [Sprig functions](https://masterminds.github.io/sprig/). The output may emit one or more Kubernetes manifests separated by YAML document markers. The following Sprig functions are removed for safety: `env`, `expandenv`, `getHostByName`.

Rendering is strict: a reference to a value that does not exist fails the render and names the missing key, instead of silently emitting `<no value>`. See [Gotemplate](../concepts/gotemplate.md#missing-keys-are-an-error).

### Helm

`spec.helm` references a chart by repository URL, chart name, and `SemVer` 2 version:

- `HTTP`/`HTTPS` repositories: `url: https://charts.example.com`
- OCI registries: `url: oci://ghcr.io/org/charts`

Both Helm v3 and v4 SDKs are bundled. Pick with `spec.helm.version: v3` or `v4`. When omitted, `v3` is the default. Optional `spec.helm.valuesTemplate` is itself a Go template that, after rendering, is parsed as YAML and merged over the chart's default values.

Private repositories are supported via `spec.helm.chart.repository.auth.secretRef`, which references a `Secret` in the **Template's** namespace (not the consumer's).

## Available data

Both engines see the same context object:

- `.parameters`, the resolved parameter map.
- `.instance.name`, `.instance.namespace`, `.instance.labels`, metadata of the consuming `TemplateInstance`.

!!! important
    If a rendered manifest omits `metadata.namespace`, the operator sets it to the `TemplateInstance`'s namespace before applying.

## Typed parameters

A `Template` declares the parameters it accepts. Each one may carry a literal default (a string, number, bool, list, or object), a `type` that is validated, and rules: `required` forces the consumer to supply a value, `disableOverride` forbids it, and `exposeInStatus` publishes the resolved value. See [Parameters](../concepts/parameters.md).

## Dynamic parameter resolution

`TemplateInstance` parameter overrides may resolve their value at render time:

| Source | Field | Reads |
|--------|-------|-------|
| Secret | `valueFrom.secretKeyRef` | A specific key, base64-decoded |
| ConfigMap | `valueFrom.configMapKeyRef` | A specific key |
| Any resource | `valueFrom.objectFieldRef` | A JSONPath expression evaluated against the resource (GET mode) or against a list of resources (LIST mode, when `name` is omitted) |

`objectFieldRef` returns the value of one field in GET mode; it always returns a list in LIST mode so templates can `{{range}}` safely. A LIST can be narrowed to the namespaces that match a `namespaceSelector`, and to the objects that match a `labelSelector`. A LIST that matches nothing is an empty list, not an error.

With `sync.mode: revert` or `strict`, the operator dynamically watches every resource referenced by `valueFrom`, and re-reconciles the `TemplateInstance` when the source changes.

A `defaultValue` may be set on each `TemplateInstance` parameter; it is used only when paired with `valueFrom`, and applies when the source cannot be read (missing resource, missing key, missing permission, and so on). A fallback is recorded in status, so it does not go unnoticed.

## Per-instance identity

By default the operator reads `valueFrom` sources with its own service account. With `spec.serviceAccountRef`, a `TemplateInstance` names a `ServiceAccount` in its own namespace, and the operator reads and watches the sources as that account. A tenant can then read only what its own RBAC allows. See [Resolution identity](../concepts/parameters.md#resolution-identity).

## Target namespace control

`Template.spec.targetNamespaces` decides which consumer namespaces are allowed to instantiate the `Template`:

- Omitted entirely → same namespace as the `Template` only (default).
- `explicit.allow.literal: ["*"]` → all namespaces.
- `explicit.allow.literal: [...]` → explicit allow-list.
- `selector` → namespaces whose labels match the `LabelSelector`.
- A namespace is permitted if it matches the explicit list **or** the selector.

If a `TemplateInstance` is created in a non-permitted namespace, the controller sets the `TargetNamespaceAllowed` condition to `False` and refuses to render.

## Drift protection

`Template.spec.sync.mode` selects how far the operator follows the resources it rendered:

- `off` (default): apply once, then freeze. Manual edits survive, and later input changes are not applied.
- `revert`: keep reconciling. Drift is reverted, and a deleted resource is created again.
- `strict`: everything `revert` does, plus an admission webhook that rejects edits and deletes of rendered resources.

`sync.ignoreFields` exempts field paths, for example `spec.replicas` under an autoscaler. See [Sync](../concepts/sync.md).

## Outputs

`Template.spec.outputs` reads values back from the rendered resources into `TemplateInstance.status.outputs`: an allocated address, a generated name, the health of every rendered workload. A consumer, or another `Template`, reads them from one object. See [Outputs](../concepts/outputs.md).

## Lifecycle and clean-up

- `Template` deletion is **blocked** while any `TemplateInstance` references it, the controller publishes the `Deleting` condition with reason `DeletionBlocked`.
- `TemplateInstance` deletion disposes of every resource the instance owns, then removes the instance's finalizer.
- Resources that a new render no longer contains are cleaned up after a successful apply.
- A rendered resource annotated `templates.v2.stakater.com/deletion-policy: Orphan` is kept, not deleted, when the operator stops managing it. Helm's `helm.sh/resource-policy: keep` works as an alias.
- The operator deletes only what it can prove it applied. A label that another controller copied onto its own object does not put that object at risk.

See [Lifecycle](../concepts/lifecycle.md).

## Status reporting

Every CR exposes:

- `status.phase`, `Valid`/`Invalid`/`Error` for `Template`; `Ready`/`Failed` for `TemplateInstance`.
- `status.observedGeneration`, last `metadata.generation` reconciled.
- `status.conditions[]`, Kubernetes-standard with `Type`, `Status`, `Reason`, `Message`, `LastTransitionTime`, `ObservedGeneration`.

`TemplateInstance` additionally exposes:

- `status.resolvedParameters`, the source of each parameter after merging defaults and overrides, and whether it fell back to its `defaultValue`.
- `status.renderedResources`, identity (`apiVersion`/`kind`/`name`/`namespace`) plus per-resource `observedGeneration` and `status` (empty for successfully applied, `Failed` when the operator is retrying) for every applied resource.
- `status.resolvedTemplateRef`, the `name`/`namespace`/`generation` of the `Template` that was actually rendered.
- `status.matchedNamespaces`, the namespaces a `namespaceSelector` parameter read.
- `status.outputs`, the values extracted by the `Template`'s outputs.

See [Status](../concepts/status.md).

## Metrics

The operator republishes the state of every `TemplateInstance` as Prometheus series: its phase, its `Ready` and `Synced` conditions, the number of rendered resources, and a reconcile counter for each instance. A failed template distribution can therefore raise an alert. See [Logs and metrics](../architecture/logs-metrics.md).

## Validation at template-creation time

The `Template` controller dry-run renders new and updated templates as soon as they are created. For Helm templates this includes pulling the chart, verifying the source is reachable, and rendering with the `valuesTemplate` output. The result is reported via:

- `ParametersValid`, every parameter default matches its declared type.
- `Valid`, template spec parses and renders.
- `SourceAccessible`, for Helm: chart could be pulled.
- `DryRunRendered`, render produces valid YAML.

For a `gotemplate` `Template`, dry-run is skipped when any parameter has no literal default value (since the runtime type cannot be guessed safely).
