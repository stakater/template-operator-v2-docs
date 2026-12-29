# Benefits of Template Operator v2

Template Operator v2 lets a platform team define reusable template artifacts (Go templates or Helm charts) that consumer teams instantiate into their own namespaces with their own parameters. The operator handles rendering, applying, finalization, and clean-up.

## 1. Author once, instantiate many

Platform teams maintain a single `Template` in their provider namespace. Any number of `TemplateInstance` resources, in any permitted consumer namespace, can render that `Template` with their own parameter overrides.

## 2. Two rendering engines

A `Template` is either a Go template (`spec.gotemplate`), with the full Go `text/template` syntax plus a sandboxed [Sprig](https://masterminds.github.io/sprig/) function set, or a Helm chart (`spec.helm`) pulled from an `HTTP`, `HTTPS`, or OCI repository. Exactly one is required; the API forbids both. The same parameter machinery feeds either engine.

## 3. Parameter resolution at render time

Parameter overrides on a `TemplateInstance` can be:

- Literal strings.
- `valueFrom.secretKeyRef` / `configMapKeyRef`, resolves a key from a `Secret` or `ConfigMap` at render time.
- `valueFrom.objectFieldRef`, resolves a JSONPath against any cluster resource by GVK, in either GET (named resource) or LIST (all resources of a kind, with wildcards) mode. A LIST can select namespaces and objects by label, so one `TemplateInstance` can follow every tenant namespace as namespaces come and go.

!!! note
    Resolution is fail-fast: if any single parameter can't be resolved, the instance does not render with partial values.

## 4. Namespace-scoped authorization

A `Template`'s `targetNamespaces` field controls which consumer namespaces are allowed to instantiate it. The default, when `targetNamespaces` is omitted, is that only `TemplateInstance`s in the `Template`'s own namespace are permitted. An explicit allow-list, a namespace label selector, or the wildcard `*` opens it up further.

A `TemplateInstance` can also name a `ServiceAccount` in its own namespace with `serviceAccountRef`. The operator then reads parameter sources as that account, so a tenant reads only what its own RBAC allows.

## 5. Standard Kubernetes status reporting

Every CR follows Kubernetes status conventions: a `phase`, an `observedGeneration`, and a list of `conditions` with `Reason` and `Message`. There is no operator-specific status format to learn, `kubectl describe`, `kubectl wait --for=condition=Ready` on a `TemplateInstance`, and tools like ArgoCD integrate naturally.

## 6. Rendered-resource lifecycle is tracked

The operator labels each rendered resource with its owner and records its `apiVersion`, `kind`, `name`, and `namespace` in `status.renderedResources`. Deleting the `TemplateInstance` cleanly removes every rendered resource. With `sync.mode: revert` or `strict`, updating a `Template` to render a smaller set causes orphans to be deleted on the next reconcile.

Two safeguards keep the clean-up from going too far. A resource annotated with the deletion policy `Orphan` is kept when the operator lets go of it. And the operator deletes only what it can prove it applied itself, so an object that merely carries a copied label is left alone.

## 7. GitOps-friendly

Both CRs are plain Kubernetes resources with declarative spec. Anything you can express in YAML you can manage with Argo CD, Flux, or `kubectl apply -f`.

## 8. Drift protection when you want it

A `Template` chooses how closely the operator guards what it rendered: apply once and step back (`off`), revert every change (`revert`), or reject changes at admission (`strict`). The choice is one field, and `ignoreFields` leaves room for controllers that own part of a resource, such as an autoscaler.

## 9. Values flow back

Outputs lift runtime values of the rendered resources, such as an allocated IP or the readiness of each workload, onto the `TemplateInstance` status. Consumers read one object, not every rendered resource.

## 10. Ready for alerting

The operator publishes the state of every `TemplateInstance` as Prometheus series. A failed template distribution means that tenants lack secrets and configuration they were promised; the series make that failure visible to alerting and not only to someone who reads the CR.
