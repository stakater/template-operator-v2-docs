# Architecture

Template Operator v2 ships as a single controller-manager Deployment. The same process hosts two independent reconcilers, one for `Template` and one for `TemplateInstance`, alongside the Helm renderer pool, the dynamic-informer registry, and the admission webhook. The reconcilers are separate goroutines and share no state directly; they coordinate through the API server and the informer cache.

## Components

| Name | Type | Description |
|------|------|-------------|
| `controller-manager` | Deployment | One pod (default replicas: 1) that runs both reconcilers, the Helm renderer pool, the dynamic-informer registry, the admission webhook server, and the metrics server. Leader election is enabled via `--leader-elect`. |
| `Template` reconciler | Goroutine | Validates `Template` CRs: checks parameter defaults against their types, parses the Go template, dry-run renders it (when all parameters have literal defaults), and for Helm templates pulls the chart from the configured repository. For a `strict` `Template` that uses `gotemplate`, it also reports whether the admission webhook is in place. |
| `TemplateInstance` reconciler | Goroutine | Resolves parameters, renders the template, applies rendered resources via server-side apply, tracks them in `status.renderedResources`, cleans up resources that are no longer rendered, and resolves outputs. |
| Helm renderer pool | In-process | Two `ChartRenderer` implementations (one for Helm v3 SDK, one for Helm v4 SDK) selected by `Template.spec.helm.version`. |
| Dynamic informer registry | In-process | Starts and stops watches at runtime, for kinds that are only known from the CRs. Re-enqueues the `TemplateInstance` when a watched object changes. Resync period: 30 seconds. |
| Client factory | In-process | Builds one client per identity: the operator's own, and one for each `ServiceAccount` named by a `serviceAccountRef`, through impersonation. Clients are shared and dropped when no longer used. |
| Admission webhook | In-process `HTTPS` server | Serves `/validate-rendered-resource` on port 9443. Rejects UPDATE and DELETE on resources rendered by `strict` templates. Enabled with `--enable-webhooks`, which the chart passes. |
| Metrics publisher | In-process | Publishes the state of every `TemplateInstance` as Prometheus series on the metrics endpoint. |

## Watches

The `TemplateInstance` controller watches four sources:

- `TemplateInstance` itself (predicate: `GenerationChangedPredicate ∨ AnnotationChangedPredicate`).
- `Template` (re-enqueues every `TemplateInstance` that references the changed `Template`; an instance that is frozen under `sync.mode: off` is skipped).
- `Namespace` (re-enqueues every `TemplateInstance` with an `objectFieldRef.namespaceSelector` that matches the namespace's labels, before or after the change).
- A generic event channel fed by the dynamic informer registry.

The `Template` controller watches only itself.

The dynamic informer registry holds up to three sets of watches for each `TemplateInstance`:

| Watch set | Watches | Active when | Runs as |
|-----------|---------|-------------|---------|
| Parameter sources | The `Secret`s, `ConfigMap`s, and other kinds that `valueFrom` reads, in the namespaces it reads them from | The instance has `valueFrom` parameters and is not frozen | The identity that reads the parameters |
| Rendered resources | Every rendered kind, in the namespaces the instance rendered into | `sync.mode` is `revert` or `strict` | The operator |
| Output sources | The rendered kinds that `spec.outputs` reads from | `sync.mode` is `off` and the `Template` declares outputs | The operator |

Instances that watch the same kind in the same namespace under the same identity share one informer.

## How a TemplateInstance is reconciled

1. Fetch the `Template`. If it is missing, report `TemplateNotFound` and retry after 30 seconds.
1. If the instance is frozen (`sync.mode: off`, applied cleanly once), only refresh the outputs and stop.
1. Check the instance's namespace against the `Template`'s `targetNamespaces`.
1. Pick the identity that reads the parameters: the `serviceAccountRef` account, or the operator.
1. Resolve every parameter and start the parameter watches.
1. Render the template or the chart, and stamp the ownership metadata on each object.
1. Validate the whole render: deletion-policy values first, then a server-side dry run of every object. A failure stops here, and nothing is written.
1. Record where the instance renders (`status.trackedResources`).
1. Apply each object with server-side apply. Under `revert` and `strict`, an object without drift is skipped.
1. Discover the resources the instance owns and dispose of those the render no longer contains.
1. Maintain the drift or output watches, resolve the outputs, and write the status.

See [Lifecycle](../concepts/lifecycle.md) and [Sync](../concepts/sync.md) for the details of each step.

## Command-line flags

| Flag | Default | Purpose |
|------|---------|---------|
| `--leader-elect` | `false` | Enable leader election. The chart passes it. |
| `--enable-webhooks` | `false` | Serve the admission webhook that enforces `sync.mode: strict`. The chart passes it. |
| `--health-probe-bind-address` | `:8081` | Address of the liveness and readiness probes. |
| `--metrics-bind-address` | `0` | Address of the metrics endpoint. `0` turns the endpoint off. Use `:8443` for `HTTPS` or `:8080` for `HTTP`. The chart passes `:8443`. |
| `--metrics-secure` | `true` | Serve metrics over `HTTPS` with authentication and authorization. |
| `--webhook-cert-path`, `--webhook-cert-name`, `--webhook-cert-key` | empty, `tls.crt`, `tls.key` | Location of the webhook certificate. When the path is empty, the default directory of the webhook server is used, where the chart mounts the certificate `Secret`. |
| `--metrics-cert-path`, `--metrics-cert-name`, `--metrics-cert-key` | empty, `tls.crt`, `tls.key` | Location of a certificate for the metrics endpoint. Without one, the endpoint uses a self-signed certificate. |
| `--enable-http2` | `false` | Enable `HTTP/2` for the metrics and webhook servers. |

With `--enable-webhooks`, the operator must know its own service account, because the webhook lets that account through. It reads the account from the `NAMESPACE` and `SERVICE_ACCOUNT` environment variables, which the chart sets from the pod's own fields, or from `SELF_SERVICE_ACCOUNT`. If neither is available, the operator exits at startup.

## Metrics & probes

| Endpoint | Default | Purpose |
|----------|---------|---------|
| `/healthz` | `:8081` | Liveness, controller-runtime `healthz.Ping`. |
| `/readyz` | `:8081` | Readiness, controller-runtime `healthz.Ping`. |
| `/metrics` | `:8443` `HTTPS` (the chart's setting; off without `--metrics-bind-address`) | Controller-runtime metrics and the `TemplateInstance` series. Authn/authz via `WithAuthenticationAndAuthorization` filter when `--metrics-secure=true`. See [Logs and metrics](./logs-metrics.md). |

`HTTP/2` is disabled by default for both metrics and webhook servers (see [GHSA-qppj-fm5r-hxr3](https://github.com/advisories/GHSA-qppj-fm5r-hxr3) and [GHSA-4374-p667-p6c8](https://github.com/advisories/GHSA-4374-p667-p6c8)).

## Container image

The image is built on the Red Hat Universal Base Image 9 (`ubi-micro`). It runs as the non-root user `65532`, and the chart applies a restricted security context: no privilege escalation, all capabilities dropped, and `seccompProfile` set to `RuntimeDefault`. Helm keeps its cache in an `emptyDir` volume.
