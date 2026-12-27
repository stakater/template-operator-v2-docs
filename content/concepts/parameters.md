# Parameters

Parameters bridge the provider's `Template` and the consumer's `TemplateInstance`. The provider declares what the template accepts; the consumer supplies values. The operator resolves the merge at render time.

## Two sides

Parameters appear in two places:

- **`Template.spec.parameters`**: provider-side declarations. Each declares a parameter name and may set a literal default, a type, and override rules.
- **`TemplateInstance.spec.parameters`**: consumer-side overrides. Each is either a literal `value` or a dynamic `valueFrom` that resolves at render time.

A parameter name in the instance must match a name declared on the `Template`. Unknown names are rejected with `ParametersValid=False, Reason=InvalidParameter`.

## Resolution

For each parameter declared on the `Template`:

1. If the `TemplateInstance` overrides it, the override is resolved (literal or `valueFrom`).
1. Otherwise the `Template`'s `value` default is used.
1. If neither exists, the parameter resolves to an empty value (`""`, or `[]` / `{}` for an `array` / `object` type). A `required` parameter without an override fails instead, with `ParametersValid=False, Reason=InvalidParameter`.

Every declared parameter is therefore always present in `.parameters`. A reference to a declared parameter never fails the render; a reference to a name that is not declared does (see [missing keys are an error](./gotemplate.md#missing-keys-are-an-error)).

Resolution is **fail-fast**: if any single parameter can't be resolved, the entire `TemplateInstance` does not render. Rendering with missing parameter values would produce non-deterministic manifests that are rarely safe to apply. The operator retries a failed resolution every 30 seconds.

## Provider-side declarations

A `TemplateParameterDefinition` is the shape of one entry in `Template.spec.parameters`.

| Field | Purpose |
|-------|---------|
| `name` | Required. Must be unique within the `Template`. |
| `value` | Optional literal default: a string, number, bool, list, or object. |
| `type` | Optional. One of `string`, `number`, `bool`, `array`, `object`. Validates both the default and any instance override. |
| `required` | Optional. When `true`, the `TemplateInstance` MUST provide a value (the `Template` default, if any, is ignored). |
| `disableOverride` | Optional. When `true`, the `TemplateInstance` MUST NOT supply its own value. |
| `exposeInStatus` | Optional. When `true`, the resolved value is recorded in `status.resolvedParameters[].value`. |

!!! note "`required` and `disableOverride` cannot both be `true`"
    The combination is rejected by CRD-level validation. `required` demands a consumer override; `disableOverride` forbids one.

### Literal defaults

`value` takes any YAML value, not only a string. A list or an object reaches the template as a native list or map, so `range`, `index`, and `toJson` work on it directly:

```yaml
spec:
  parameters:
    - name: replicas
      type: number
      value: 2
    - name: tolerations
      type: array
      value:
        - key: dedicated
          operator: Exists
    - name: resources
      type: object
      value:
        limits:
          cpu: 500m
          memory: 256Mi
  gotemplate: |
    ...
          tolerations: {{ .parameters.tolerations | toJson }}
          resources: {{ .parameters.resources | toJson }}
```

Rules for a default:

- A top-level number is passed to the template as its exact text (`2` becomes `"2"`), so string helpers work on it. Numbers nested inside a list or object stay numbers.
- `value: null` counts as no default.
- When `type` is set, a default that does not match it marks the `Template` `Invalid`, with `ParametersValid=False, Reason=InvalidParameter`.

### What the template receives

The type of `.parameters.<name>` depends on where the value came from:

| Source | Type in the template |
|--------|----------------------|
| `Template` default: string | string |
| `Template` default: number | string (the exact text of the number) |
| `Template` default: bool | bool |
| `Template` default: list or object | list or map |
| Instance `value` | string, always |
| `secretKeyRef` / `configMapKeyRef` | string |
| `objectFieldRef` with `name` (GET) | the value of the field: a string, number, bool, list, or map |
| `objectFieldRef` without `name` (LIST) | list, always |
| `defaultValue` fallback | string |
| No default and no override | `""`, or `[]` / `{}` for an `array` / `object` type |

!!! warning "A bool override arrives as a string"
    An instance `value` is always a string, and Go templates treat every non-empty string as true. With `value: "false"` from an instance, `{{ if .parameters.tlsEnabled }}` is **true**. Compare the text instead: `{{ if eq (toString .parameters.tlsEnabled) "true" }}`.

### `type` and what it validates

`type` is a validation hint:

- `string`: any scalar value is accepted.
- `number`: must parse via Go's `strconv.ParseFloat` (e.g. `"3"`, `"3.14"`, `"-2.5e10"` are accepted; `"three"` is rejected).
- `bool`: must parse via `strconv.ParseBool` (e.g. `"true"`, `"false"`, `"1"`, `"0"` are accepted; `"yes"` is rejected).
- `array` / `object`: the value must be a list / an object. A plain string never satisfies them.

!!! important
    When an `objectFieldRef` resolves to a list or map, it cannot satisfy a scalar `type` such as `string`. Use `array` or `object` for those. The reverse also holds: an instance `value` is a string, so it can never satisfy `array` or `object`. A consumer overrides such a parameter through `objectFieldRef`, or the provider declares a `string` parameter and decodes it in the template with `mustFromJson`.

### `required` semantics

A `required: true` parameter forces the consumer to override it. Even if the `Template` has a `value` default, the default is ignored; the consumer must supply a value.

**Usage**: for values the consumer must consciously choose, such as database hostnames, TLS certificate names, or namespace selectors. Avoid `required` for parameters that already have safe defaults, since it forces every `TemplateInstance` to redeclare values the `Template` could have provided.

### `disableOverride` semantics

A `disableOverride: true` parameter is read-only from the consumer's point of view. An attempted override surfaces as `ParametersValid=False, Reason=OverrideNotAllowed`.

**Usage**: for values the platform team owns, such as image registries, mandatory labels, or security-relevant settings.

### `exposeInStatus` semantics

By default `status.resolvedParameters[]` only records the *source* of each parameter (which literal, or which `valueFrom`). The resolved value itself is **not** written to status; useful when values may be secrets.

`exposeInStatus: true` opts a specific parameter into having its resolved value written to `status.resolvedParameters[].value`. A list or an object is recorded as JSON text.

A parameter that an [output](./outputs.md) source name refers to needs `exposeInStatus: true` under `sync.mode: off`; see [Sync](./sync.md#limitation-templated-output-sources-need-exposeinstatus).

!!! warning
    `exposeInStatus: true` should be treated as a declaration that the parameter's value is public information. Never set it on parameters resolved from a `Secret`.

## Instance-side overrides

A `TemplateParameter` on the `TemplateInstance` has three shapes:

1. **Literal**: `value: "..."`.
1. **Dynamic**: `valueFrom: { ... }` reading from a cluster resource.
1. **Dynamic with fallback**: `valueFrom: { ... }` plus `defaultValue: "..."`.

### Validation rules

The CRD rejects a `TemplateInstance` parameter that:

- Sets neither, or both, of `value` and `valueFrom`.
- Sets `defaultValue` without `valueFrom`.
- Sets both `value` and `defaultValue`.
- Sets more than one source inside `valueFrom`.

### `valueFrom.secretKeyRef` and `configMapKeyRef`

Read a specific key from a `Secret` or `ConfigMap`. `Secret` values are base64-decoded automatically. `namespace` is optional and defaults to the `TemplateInstance`'s namespace.

```yaml
valueFrom:
  secretKeyRef:
    name: db-credentials
    key: password
```

### `objectFieldRef` (GET vs LIST)

`objectFieldRef` evaluates a JSONPath against any cluster resource, identified by GVK.

**GET mode**, when `name` is set, the operator reads that one resource with a GET and evaluates the JSONPath against it. The result is the value of the field: usually a scalar, but a list or a map when the path points at one. A path that matches several values returns them as a list.

```yaml
valueFrom:
  objectFieldRef:
    apiVersion: networking.k8s.io/v1
    kind: Ingress
    name: my-ingress
    namespace: team-a
    jsonPath: .status.loadBalancer.ingress[0].ip
```

GET mode always requires a `namespace` for namespaced GVKs.

**LIST mode**, when `name` is omitted, the operator runs a LIST of the resources of the GVK and evaluates the JSONPath against the list, which is available as `.items`. **Always returns a list**, even for single matches, so templates can `{{range}}` safely.

```yaml
valueFrom:
  objectFieldRef:
    apiVersion: v1
    kind: ConfigMap
    namespace: team-alpha
    jsonPath: .items[*].metadata.name
```

JSONPath rules:

- Must start with a dot (`.metadata.name`).
- Do not wrap in `{}`; the operator wraps it internally.

### Choosing what a LIST reads

Three optional fields narrow a LIST. `namespace` and `namespaceSelector` choose **where** to list; `labelSelector` chooses **which objects to keep**, so it combines with either.

| Field | Effect |
|-------|--------|
| `namespace` | List in that namespace only. |
| `namespaceSelector` | List in every namespace whose labels match the selector. |
| neither | For namespaced GVKs, list across all namespaces. For cluster-scoped GVKs there is nothing to choose. |
| `labelSelector` | Keep only the objects whose own labels match. Works for cluster-scoped kinds too. |

`namespace` and `namespaceSelector` are mutually exclusive. `namespaceSelector` and `labelSelector` are valid in LIST mode only, and each needs at least one `matchLabels` or `matchExpressions` entry. All of this is enforced by CRD validation.

```yaml
valueFrom:
  objectFieldRef:
    apiVersion: v1
    kind: ConfigMap
    namespaceSelector:              # where: every tenant namespace
      matchLabels:
        kind: tenant
    labelSelector:                  # what: only the published ConfigMaps
      matchLabels:
        app.kubernetes.io/part-of: catalog
    jsonPath: .items[*].metadata.name
```

To select `Namespace` objects themselves, use `labelSelector`: a `Namespace` is cluster-scoped, so `namespaceSelector` does not apply to it.

```yaml
valueFrom:
  objectFieldRef:
    apiVersion: v1
    kind: Namespace
    labelSelector:
      matchLabels:
        tenant: alpha
    jsonPath: .items[*].metadata.name
```

How a LIST behaves:

- **No match is an empty list, not an error.** The parameter resolves to `[]`, the template renders nothing for it, and whatever was rendered for objects that are gone is cleaned up. A selector with a typo therefore removes everything that was rendered for it.
- **Terminating namespaces are left out.** A LIST omits a `Namespace` that is being deleted, and the objects inside one, so that what was rendered for it is released.
- **`namespaceSelector` follows the cluster.** The matched set is kept current as namespaces are created, deleted, or relabelled. The namespaces that were read are reported in [`status.matchedNamespaces`](./status.md#matchednamespaces), and items are ordered by namespace name.
- **A namespace the reading identity may not list is skipped**, as if it did not match. Neither the status nor an error names it, so a selector that spans tenants does not reveal other tenants' namespaces. The operator re-checks every 2 minutes, because the `RoleBinding` that would open the namespace is not watched.
- **`namespaceSelector` on a cluster-scoped GVK is an error**: `ParametersValid=False, Reason=InvalidParameter`.

### `defaultValue` semantics

`defaultValue` is used only when paired with `valueFrom`, and applies when the source cannot be **read**. It is always a string.

```yaml
valueFrom:
  secretKeyRef:
    name: db-credentials
    key: password
defaultValue: changeme
```

- `Secret` doesn't exist → resolution fails → `changeme` is used.
- `Secret` exists but the `password` key is missing → resolution fails → `changeme` is used.
- `Secret` exists, key exists, value is `""` → resolution succeeds with an empty value, which is used as-is. `defaultValue` is **not** applied to successfully-resolved empty values.

A fallback does not fail the instance, but it is visible. The parameter's status entry records it, and the `ParametersValid` message names every parameter that fell back:

```yaml
status:
  resolvedParameters:
    - name: dbPassword
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: password
      usedDefault: true
      fallbackReason: SourceNotFound
```

| `fallbackReason` | The source could not be read because |
|------------------|---------------------------------------|
| `SourceNotFound` | The referenced resource does not exist. |
| `AccessDenied` | The reading identity lacks RBAC for it, typically a missing `RoleBinding`. |
| `ResolutionFailed` | Anything else about the data: the key is missing, the JSONPath matched nothing, or the kind is not installed. |

`defaultValue` is **not** used, and the instance fails, when the problem is not missing data:

- A spec error: a malformed selector, or `namespaceSelector` on a cluster-scoped GVK.
- An infrastructure error: the API server is unreachable, times out, or returns a server error.
- A missing `serviceAccountRef` identity; see [Resolution identity](#resolution-identity).

A LIST that matches nothing is not a failure either: it resolves to an empty list, and `defaultValue` is not used. Do not set `defaultValue` on a LIST-mode parameter; a string cannot stand in for a list.

While a parameter is on its `defaultValue` under `sync.mode: revert` or `strict`, the real value is picked up once the source appears: at once when the operator can watch the source, and within 2 minutes when it cannot. Under `sync.mode: off` a fallback at the first clean apply is final; see [Sync](./sync.md#what-counts-as-the-first-clean-apply).

## Resolution identity

By default the operator reads every `valueFrom` source with its **own** service account. `TemplateInstance.spec.serviceAccountRef` makes it read them as a `ServiceAccount` in the instance's namespace instead, so that account's RBAC decides what the instance can read:

```yaml
apiVersion: templates.v2.stakater.com/v2alpha1
kind: TemplateInstance
metadata:
  name: app
  namespace: team-a
spec:
  serviceAccountRef:
    name: tenant-reader
  templateRef:
    name: app-template
    namespace: provider
  parameters:
    - name: dbPassword
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: password
```

- The `ServiceAccount` is always looked up in the `TemplateInstance`'s own namespace. The field has no `namespace`, so an instance cannot assume an identity from another tenant's namespace.
- The operator **impersonates** the account for parameter reads and for the watches on their sources. No token is created.
- Only parameter resolution changes identity. Rendered resources are still applied, drift-checked, cleaned up, and read for [outputs](./outputs.md) with the operator's own service account.
- The operator needs the `impersonate` verb on `serviceaccounts`. The chart does not grant it; see [Granting impersonation](../installation/kubernetes.md#granting-impersonation-for-serviceaccountref).

Two failures are reported before any parameter is resolved, so `defaultValue` does not apply to them. Both are retried every 30 seconds:

| `ParametersValid=False` reason | Cause |
|--------------------------------|-------|
| `ServiceAccountNotFound` | The named `ServiceAccount` does not exist in the instance's namespace. |
| `ImpersonationNotPermitted` | The operator's own service account may not impersonate it. |

A source the account may not read fails with `Reason=ParameterAccessDenied`, or falls back to `defaultValue` with `fallbackReason: AccessDenied`.

See [Reading parameters as a tenant ServiceAccount](../how-to-guides/reading-parameters-as-a-serviceaccount.md) for a worked example, and [Security model](./security.md) for why multi-tenant clusters should require it.

## Watch semantics

For every `valueFrom` source, the operator registers a watch via its dynamic informer registry, under the same identity that reads the source. Changes to the source trigger re-reconciliation of the `TemplateInstance`. This is how secret rotation, ConfigMap edits, and ingress IP assignment propagate without a manual `kubectl edit`.

This applies to `sync.mode: revert` and `strict` only. With `sync.mode: off`, the instance freezes after its first clean apply: the parameter watches are released, and source changes no longer propagate — see [Sync](sync.md).

A watch needs `list` and `watch` on the kind, in the namespace the source lives in. Reading a named source needs only `get`. An identity with `get` alone therefore resolves the parameter but cannot watch it. The `ParameterWatchesActive` condition reports which case applies:

| Status | Reason | Meaning |
|--------|--------|---------|
| `True` | `WatchesActive` | Every parameter source is being watched. |
| `False` | `WatchesPending` | A watch has not synced yet. Normal for the first 30 seconds. |
| `False` | `WatchesInactive` | A watch never synced, usually because the reading identity lacks `list` / `watch`. The message names the sources. |

The condition never changes `Ready`: the rendered resources are correct, only change detection is degraded. While it is `WatchesInactive`, the operator re-reads the sources every 2 minutes instead. An instance without `valueFrom` parameters has no such condition.

If the GVK referenced by an `objectFieldRef` cannot be resolved (for example, a CRD that isn't installed), the operator skips setting up a watch for that source. Parameter resolution will still fail at reconcile time, surfaced as `ParametersValid=False, Reason=ParameterResolutionFailed`.

## RBAC

The identity that reads the parameters, the operator's service account or the `serviceAccountRef` account, needs:

- `get` on every source read by name (`secretKeyRef`, `configMapKeyRef`, `objectFieldRef` with `name`).
- `list` and `watch` on the kind in the source's namespace, for change detection and for LIST mode. An `objectFieldRef` without `namespace` or `namespaceSelector` on a namespaced kind needs them cluster-wide.
- With `namespaceSelector`: `list` and `watch` on the target kind in each matched namespace. Per-namespace `RoleBinding`s suffice. The operator's own service account finds the matching namespaces, so the reading identity needs no permission on `namespaces`.

The chart grants the operator only `Namespace` reads: grant every kind referenced by `secretKeyRef`, `configMapKeyRef`, or `objectFieldRef` through the chart's `rbac.additionalRules`. See [Granting permissions to rendered kinds](../installation/kubernetes.md#granting-permissions-to-rendered-kinds).

## See also

- [Parameters and overrides](../how-to-guides/parameters-and-overrides.md) for examples.
- [Parameter validation](../how-to-guides/parameter-validation.md) for guidance on choosing `type` / `required` / `disableOverride` / `exposeInStatus`.
- [Reading parameters as a tenant ServiceAccount](../how-to-guides/reading-parameters-as-a-serviceaccount.md) for `serviceAccountRef`.
- [API reference: `TemplateParameterDefinition`](../reference/api.md#templateparameterdefinition) and [`TemplateParameter`](../reference/api.md#templateparameter).
