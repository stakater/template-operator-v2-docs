# Logs and Metrics

This page describes the operator's runtime signals: structured logs and the metrics endpoint. For how to read CR status fields (conditions, phase, observed generation, resolved parameters, rendered resources), see [Status](../concepts/status.md).

## Logs

The operator uses controller-runtime's structured logger. Every reconcile loop logs at info level on success and error level on failure, with structured fields for `name`, `namespace`, and resource identity. Notable messages:

- `Added finalizer to Template/TemplateInstance`, first-pass after a new resource is observed.
- `Successfully validated Template`, Template controller finished a happy path.
- `Skipping dry-run render: template has parameters without literal values that will be resolved at runtime`, explains why `DryRunRendered` is `False/DryRunSkipped`.
- `Cannot delete Template - still in use by TemplateInstances`, explains why a `Template` deletion is held.
- `Strict-mode Template without active enforcement`, the admission webhook is not in place for a `strict` `Template`.
- `Successfully reconciled TemplateInstance`, instance happy path.
- `Applied resource successfully`, emitted per rendered resource.
- `Drift detected, re-applying resource`, a rendered resource differed from the render under `revert` or `strict`.
- `Deleted rendered resource`, emitted per resource during cleanup.
- `Released rendered resource; it is no longer managed`, a resource with the deletion policy `Orphan` was let go.
- `Skipping resource this instance cannot prove it applied; leaving it in place`, a labelled object was not deleted because the operator did not apply it. Logged once for each object.
- `parameter resolved via defaultValue fallback`, a `valueFrom` source could not be read and the `defaultValue` was used.
- `namespaceSelector resolved`, the namespaces a `namespaceSelector` parameter matched; logged when the set changes.
- `Failed to set up parameter watches`, non-fatal; resolution still works via direct GET/LIST but external changes won't trigger re-reconciliation.
- `Parameter watches are not delivering; relying on the periodic re-check`, the reading identity cannot `list` / `watch` a parameter source.

The operator does not record Kubernetes `Event`s. Read the conditions on the CR, or these logs.

## Metrics

The metrics server is the standard controller-runtime metrics endpoint, exposed on `:8443` (`HTTPS`) or `:8080` (`HTTP`). It is disabled by default (`--metrics-bind-address=0`); enable it with `--metrics-bind-address=:8443`. When secure, requests are filtered by `WithAuthenticationAndAuthorization`, so callers need a `ClusterRole` granting access to the metrics endpoint (the chart provides `template-operator-v2-metrics-reader`).

The endpoint serves the controller-runtime defaults: `controller_runtime_reconcile_total`, `controller_runtime_reconcile_errors_total`, `controller_runtime_reconcile_time_seconds`, the work queue and client families, plus standard Go runtime metrics. On top of these, the operator publishes the state of every `TemplateInstance`.

### Scraping

The chart does not turn the metrics endpoint on, and it ships no `ServiceMonitor`. To scrape the operator:

1. Pass `--metrics-bind-address=:8443`. The chart takes the arguments as one list, so repeat the defaults:

    ```yaml
    # values.yaml
    controllerManager:
      manager:
        args:
          - --metrics-bind-address=:8443
          - --leader-elect
          - --health-probe-bind-address=:8081
          - --enable-webhooks
    ```

1. Deploy a `ServiceMonitor` for the chart's metrics `Service`, `template-operator-v2-controller-manager-ms`, which exposes the port `https` (8443).
1. Bind the `template-operator-v2-metrics-reader` `ClusterRole` to the `ServiceAccount` that Prometheus uses. The scraper must present a token of that account.

### TemplateInstance state series

A failed template distribution means that tenants lack secrets and configuration they were promised. The phase, the `Ready` and `Synced` conditions, and the rendered-resource set live only in CR status. These series republish them for each instance, so that the promise can be alerted on.

All labels are bounded: the instance's identity, its template reference, and the closed sets of phases and reasons. The identity labels are `templateinstance` and `templateinstance_namespace`, not `instance` and `namespace`: Prometheus sets `instance` on every scraped series, and a `ServiceMonitor` sets `namespace` to the operator's namespace.

| Metric | Labels | Meaning |
|--------|--------|---------|
| `template_operator_instance_phase` | `templateinstance`, `templateinstance_namespace`, `template`, `template_namespace`, `phase` | One series for each of `Ready` and `Failed`; the one that matches `status.phase` is 1. Both are 0 until the phase is set. |
| `template_operator_instance_ready` | the first four labels, and `reason` | The `Ready` condition as 1 or 0, with its reason (`TemplateNotFound`, `ApplyFailed`, `NamespaceNotPermitted`, `DeletionBlocked`, and so on). One series for each instance. Absent until the condition is written. |
| `template_operator_instance_synced` | the first four labels, and `reason` | The `Synced` condition as 1 or 0. Reason `Frozen` is a deliberate `sync.mode: off` state, not a failure; alerts should exclude it. |
| `template_operator_instance_rendered_resources` | the first four labels | Number of resources in `status.renderedResources`. |
| `template_operator_instance_reconcile_succeeded` | the first four labels | 1 when the last reconcile returned no error, 0 when it returned one. Some failures, such as a failed status write, leave the conditions as they were; this series still shows them. |
| `template_operator_instance_reconciles_total` | `templateinstance`, `templateinstance_namespace` | Reconciles of this instance. A high rate on one instance is a reconcile storm, which the controller-wide totals of controller-runtime hide. |

Every reconcile publishes the instance's series, deletion passes included, and the reconcile that finds the instance gone drops them. An instance that is stuck in deletion keeps its series, with `ready` 0 and reason `DeletionBlocked`.

### Alerting

Each rule below has a `for:`, so a single bad scrape or a routine conflict does not fire it. Choose the durations to fit your tenants.

Each rule groups by the identity labels of the instance and drops the target labels, such as `pod` and `instance`, that change when the operator restarts. After a restart, an instance has no series until its first reconcile; the `or` branch of each rule bridges that gap with the lowest value of the past 10 minutes. Keep that window longer than the restart gap. For the length of the window, an alert for a deleted instance can stay up.

```yaml
- alert: TemplateInstanceNotReady
  expr: |
    (
      max by (templateinstance, templateinstance_namespace, template, template_namespace) (template_operator_instance_ready)
      or min by (templateinstance, templateinstance_namespace, template, template_namespace) (last_over_time(template_operator_instance_ready[10m]))
        unless on (templateinstance, templateinstance_namespace) template_operator_instance_ready
    ) == 0
  for: 15m
- alert: TemplateInstanceOutOfSync # excludes deliberate freezes
  expr: |
    (
      max by (templateinstance, templateinstance_namespace, template, template_namespace) (template_operator_instance_synced{reason!="Frozen"})
      or min by (templateinstance, templateinstance_namespace, template, template_namespace) (last_over_time(template_operator_instance_synced{reason!="Frozen"}[10m]))
        unless on (templateinstance, templateinstance_namespace) template_operator_instance_synced
    ) == 0
  for: 30m
- alert: TemplateInstanceTemplateNotFound
  expr: |
    (
      max by (templateinstance, templateinstance_namespace, template, template_namespace, reason) (template_operator_instance_ready{reason="TemplateNotFound"})
      or min by (templateinstance, templateinstance_namespace, template, template_namespace, reason) (last_over_time(template_operator_instance_ready{reason="TemplateNotFound"}[10m]))
        unless on (templateinstance, templateinstance_namespace) template_operator_instance_ready
    ) == 0
  for: 15m
- alert: TemplateInstanceReconcileFailing
  expr: |
    (
      max by (templateinstance, templateinstance_namespace, template, template_namespace) (template_operator_instance_reconcile_succeeded)
      or min by (templateinstance, templateinstance_namespace, template, template_namespace) (last_over_time(template_operator_instance_reconcile_succeeded[10m]))
        unless on (templateinstance, templateinstance_namespace) template_operator_instance_reconcile_succeeded
    ) == 0
  for: 15m
- alert: TemplateInstanceNoPhase # failed before its first status write
  expr: |
    (
      max by (templateinstance, templateinstance_namespace, template, template_namespace) (template_operator_instance_phase)
      or max by (templateinstance, templateinstance_namespace, template, template_namespace) (last_over_time(template_operator_instance_phase[10m]))
        unless on (templateinstance, templateinstance_namespace) template_operator_instance_phase
    ) == 0
  for: 15m
```

To find a reconcile storm, name the busiest instances:

```promql
topk(10, rate(template_operator_instance_reconciles_total[5m]))
```

Under `sync.mode: revert` and `strict`, every instance is reconciled about every 30 seconds by design, so read this rate against that baseline.

Frozen instances are not monitored for drift. A frozen instance never re-applies or checks its resources, so a rendered `Secret` that is deleted by hand keeps `ready` at 1. Its `synced{reason="Frozen"}` series marks it.

Pair these rules with an `absent()` watchdog on the scrape itself.
