# Parameters and Overrides

Examples of declaring parameters on a `Template` and overriding them from a `TemplateInstance`. For the resolution model, validation rules, namespace scoping, JSONPath syntax, watch semantics, and RBAC, see [Parameters](../concepts/parameters.md).

Each scenario stands alone. To try one after another on a cluster, delete the `TemplateInstance` first: under the default `sync.mode: off`, an instance does not apply a later change.

## Scenario 1: literal defaults overridden by the instance

Bill publishes a `Template` with literal defaults so simple consumers can use it without supplying anything.

```yaml
apiVersion: templates.v2.stakater.com/v2alpha1
kind: Template
metadata:
  name: app-template
  namespace: provider
spec:
  parameters:
    - name: replicas
      value: "2"
    - name: image
      value: nginx:latest
    - name: env
      value: production
    - name: dbPassword
    - name: ingressIP
  gotemplate: |
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: app
    spec:
      replicas: {{ .parameters.replicas }}
      selector:
        matchLabels:
          app: app
      template:
        metadata:
          labels:
            app: app
        spec:
          containers:
            - name: app
              image: {{ .parameters.image }}
              env:
                - name: APP_ENV
                  value: {{ .parameters.env }}
                - name: DB_PASSWORD
                  value: {{ .parameters.dbPassword | quote }}
                - name: INGRESS_IP
                  value: {{ .parameters.ingressIP | quote }}
  targetNamespaces:
    explicit:
      allow:
        literal:
          - team-a
```

Anna's `TemplateInstance` keeps the defaults except for the image:

```yaml
apiVersion: templates.v2.stakater.com/v2alpha1
kind: TemplateInstance
metadata:
  name: app
  namespace: team-a
spec:
  templateRef:
    name: app-template
    namespace: provider
  parameters:
    - name: image
      value: nginx:1.27
```

`status.resolvedParameters` lists each parameter by name. It does not record whether a literal value came from the instance or from the `Template` default; it shows the value only for parameters with `exposeInStatus: true`.

## Scenario 2: read a database password from a Secret

Anna's namespace already has a `db-credentials` Secret. She wants the `TemplateInstance` to read the password at render time so it doesn't appear in YAML or git history.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
  namespace: team-a
type: Opaque
stringData:
  password: s3cret
---
apiVersion: templates.v2.stakater.com/v2alpha1
kind: TemplateInstance
metadata:
  name: app
  namespace: team-a
spec:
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

The `Secret` value is base64-decoded automatically. With `sync.mode: revert` or `strict`, the operator subscribes to the `Secret` and re-reconciles the `TemplateInstance` whenever the password is rotated. This `Template` uses the default `sync.mode: off`, so a rotation after the first clean apply is not applied.

## Scenario 3: read the ingress IP via `objectFieldRef` (GET)

Anna wants the rendered `Deployment` to include the load-balancer IP of an existing `Ingress`. The IP is in the `Ingress.status.loadBalancer.ingress[0].ip` field.

```yaml
apiVersion: templates.v2.stakater.com/v2alpha1
kind: TemplateInstance
metadata:
  name: app
  namespace: team-a
spec:
  templateRef:
    name: app-template
    namespace: provider
  parameters:
    - name: ingressIP
      valueFrom:
        objectFieldRef:
          apiVersion: networking.k8s.io/v1
          kind: Ingress
          name: my-ingress
          namespace: team-a
          jsonPath: .status.loadBalancer.ingress[0].ip
```

`name` is set, so this is GET mode and the result is the value of that one field, here a string. The template uses `{{ .parameters.ingressIP }}` as a scalar. Until the load balancer assigns an address, the path matches nothing and the instance reports `ParametersValid=False, Reason=ParameterResolutionFailed`; it retries every 30 seconds, or you can set a `defaultValue` (Scenario 5).

## Scenario 4: list discovered services via `objectFieldRef` (LIST)

Anna wants the rendered `ConfigMap` to list every `ConfigMap` name in her namespace, no matter how many there are.

`Template`:

```yaml
spec:
  parameters:
    - name: serviceNames
  gotemplate: |
    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: discovered-services
    data:
      services: |
        {{- range .parameters.serviceNames }}
        - {{ . }}
        {{- end }}
```

`TemplateInstance`:

```yaml
spec:
  parameters:
    - name: serviceNames
      valueFrom:
        objectFieldRef:
          apiVersion: v1
          kind: ConfigMap
          namespace: team-a
          jsonPath: .items[*].metadata.name
```

Because `name` is omitted, this is LIST mode and `serviceNames` is always a list, so the template's `{{ range }}` is safe even when only one match is found. When nothing matches, the list is empty and the `ConfigMap` is rendered without entries.

## Scenario 5: fall back when the optional source is missing

Anna's chart can run with a default password but should pick up a real one from a `Secret` if it exists. She combines `valueFrom` with `defaultValue`:

```yaml
spec:
  parameters:
    - name: dbPassword
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: password
      defaultValue: changeme
```

If `db-credentials` does not exist, or the `password` key is missing, the resolution **fails** and the operator uses `changeme`. If the Secret exists with an empty `password` value, the empty string is used as-is, since the resolution succeeded.

The instance stays `Ready`, and the fallback is visible in its status:

```yaml
status:
  conditions:
    - type: ParametersValid
      status: "True"
      reason: AllParametersResolved
      message: "All parameters resolved; defaultValue used for: dbPassword (SourceNotFound)"
  resolvedParameters:
    - name: dbPassword
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: password
      usedDefault: true
      fallbackReason: SourceNotFound
```

With `sync.mode: revert` or `strict`, the operator picks the real password up once the `Secret` exists. With the default `sync.mode: off`, the instance freezes with `changeme` after its first clean apply and does not read the `Secret` later. Under `off`, create the `Secret` first, or leave `defaultValue` out so that the instance waits for it.

## Scenario 6: read from every tenant namespace with `namespaceSelector`

Bill wants one `ConfigMap` that lists every `Ingress` across the tenant namespaces. A `namespaceSelector` makes the LIST run in each namespace whose labels match, and follow the set as namespaces are added, removed, or relabelled.

`Template`:

```yaml
spec:
  parameters:
    - name: ingresses
      type: array
  gotemplate: |
    apiVersion: v1
    kind: ConfigMap
    metadata:
      name: tenant-ingresses
    data:
      ingresses: |
        {{- range .parameters.ingresses }}
        - {{ . }}
        {{- end }}
  sync:
    mode: revert
```

`TemplateInstance`:

```yaml
spec:
  parameters:
    - name: ingresses
      valueFrom:
        objectFieldRef:
          apiVersion: networking.k8s.io/v1
          kind: Ingress
          namespaceSelector:
            matchLabels:
              kind: tenant
          jsonPath: .items[*].metadata.name
```

`status.matchedNamespaces` shows which namespaces were read:

```bash
kubectl get templateinstance tenant-ingresses -n provider -o jsonpath='{.status.matchedNamespaces}'
# ["team-a","team-b"]
```

When no namespace matches, or the matched namespaces hold no `Ingress`, `ingresses` is an empty list and the `ConfigMap` has no entries. Choose a path that exists on every listed object, such as `.metadata.name`: when objects are listed but the path matches none of them, the resolution fails. A namespace that is being deleted is left out. `namespaceSelector` works for namespaced kinds only, and not together with `namespace` or `name`.

## Scenario 7: keep only labelled objects with `labelSelector`

`labelSelector` filters the listed objects by their own labels. Anna lists only the `ConfigMap`s that belong to her application:

```yaml
spec:
  parameters:
    - name: serviceNames
      valueFrom:
        objectFieldRef:
          apiVersion: v1
          kind: ConfigMap
          namespace: team-a
          labelSelector:
            matchLabels:
              app.kubernetes.io/part-of: shop
          jsonPath: .items[*].metadata.name
```

`labelSelector` combines with `namespace` and with `namespaceSelector`, and it also works for cluster-scoped kinds: it is the way to select `Namespace` objects by label. See [Rendering to many namespaces](./rendering-to-many-namespaces.md).

## Scenario 8: a list or an object as the default

A `Template` default does not have to be a string. Bill gives his `Deployment` a default set of resources and tolerations, which most consumers never touch:

```yaml
spec:
  parameters:
    - name: resources
      type: object
      value:
        requests:
          cpu: 100m
          memory: 128Mi
    - name: tolerations
      type: array
      value: []
  gotemplate: |
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: app
    spec:
      selector:
        matchLabels:
          app: app
      template:
        metadata:
          labels:
            app: app
        spec:
          tolerations: {{ .parameters.tolerations | toJson }}
          containers:
            - name: app
              image: nginx:1.27
              resources: {{ .parameters.resources | toJson }}
```

`toJson` output is valid YAML, so the values drop straight into the manifest. An instance cannot replace such a default with a literal `value`, because a literal is always a string. When consumers need to supply structured data, declare a `string` parameter and decode it in the template with `mustFromJson`.

## Scenario 9: read with the tenant's own permissions

By default every `valueFrom` read uses the operator's service account. To make Anna's instance read with an account from her own namespace, set `spec.serviceAccountRef`:

```yaml
spec:
  serviceAccountRef:
    name: tenant-reader
```

See [Reading parameters as a tenant ServiceAccount](./reading-parameters-as-a-serviceaccount.md) for the RBAC this needs.

## See also

- [Parameters](../concepts/parameters.md) for the resolution model, type validation, watch semantics, and RBAC.
- [Parameter validation](./parameter-validation.md) for `type` / `required` / `disableOverride` / `exposeInStatus`.
- [API reference: `TemplateParameter`](../reference/api.md#templateparameter).
