# On Kubernetes

This guide covers installing and uninstalling Template Operator v2 on a vanilla Kubernetes cluster using the Helm chart.

## Requirements

- A Kubernetes cluster, v1.28 or higher.
- [Helm](https://helm.sh/docs/intro/install/) v3.x.
- [kubectl](https://kubernetes.io/docs/tasks/tools/).
- [cert-manager](https://cert-manager.io/docs/installation/), installed before the chart. The chart issues the operator's webhook certificate through it.

## Installing via Helm

The Helm chart is published to GitHub Container Registry as an OCI artifact:

```bash
helm install template-operator-v2 \
  oci://ghcr.io/stakater/public/charts/template-operator-v2 \
  --namespace template-operator-system \
  --create-namespace
```

!!! note
    `template-operator-system` is the recommended namespace. The chart installs into the namespace that you pass with `--namespace`.

Wait for the controller to come up:

```bash
kubectl get pods -n template-operator-system --watch
```

The deployment is named `template-operator-v2-controller-manager` and should reach `Ready 1/1`.

## Granting permissions to rendered kinds

The chart's `ClusterRole` lets the operator manage only its own CRDs and read `Namespace`s. Before a `TemplateInstance` can render, grant the operator every kind your `Template`s render, and every kind a parameter reads through `valueFrom` (including `Secret`s and `ConfigMap`s). Add the rules through `rbac.additionalRules`:

```yaml
# values.yaml
rbac:
  additionalRules:
    - apiGroups: [""]
      resources: [configmaps, pods]
      verbs: [get, list, watch, create, update, patch, delete]
    - apiGroups: [""]
      resources: [secrets]
      verbs: [get, list, watch]
    - apiGroups: [apps]
      resources: [deployments]
      verbs: [get, list, watch, create, update, patch, delete]
```

```bash
helm upgrade --install template-operator-v2 \
  oci://ghcr.io/stakater/public/charts/template-operator-v2 \
  --namespace template-operator-system \
  -f values.yaml
```

Grant only the kinds your `Template`s need. See [Security: where rendered resources land](../concepts/security.md#where-rendered-resources-land).

What each verb is for:

| Verbs | Needed on | Used for |
|-------|-----------|----------|
| `create`, `patch` | rendered kinds | Server-side apply of the rendered resources. |
| `get`, `list` | rendered kinds | Drift detection, and discovery of the resources an instance owns. |
| `watch` | rendered kinds | Drift watches under `sync.mode: revert` and `strict`, and output refresh under `off`. |
| `update`, `delete` | rendered kinds | Cleanup: deleting a resource, or releasing one with the deletion policy `Orphan`. |
| `get`, `list`, `watch` | kinds read by `valueFrom` | Parameter resolution and change detection. Not needed for instances that set `serviceAccountRef`. |

### Granting per namespace

`rbac.additionalRules` extends the operator's `ClusterRole`, so the rules apply in every namespace. For namespaced kinds you can grant less: create a `Role` and a `RoleBinding` for the operator's service account in each namespace it may render into. The operator looks for an instance's resources only in the namespaces that instance rendered into, so it needs no cluster-wide `list`.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: template-operator-render
  namespace: team-a
rules:
  - apiGroups: [""]
    resources: [configmaps]
    verbs: [get, list, watch, create, update, patch, delete]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: template-operator-render
  namespace: team-a
subjects:
  - kind: ServiceAccount
    name: template-operator-v2
    namespace: template-operator-system
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: template-operator-render
```

## Granting impersonation for `serviceAccountRef`

A `TemplateInstance` that sets [`spec.serviceAccountRef`](../concepts/parameters.md#resolution-identity) makes the operator read parameter sources as that `ServiceAccount`. For this the operator needs the `impersonate` verb on `serviceaccounts`. The chart does not grant it, because without a scope the verb lets the operator act as any `ServiceAccount` in the cluster, which is equivalent to cluster-admin. Instances that reference an account the operator may not impersonate fail with reason `ImpersonationNotPermitted`.

Grant it as narrowly as your naming allows:

```yaml
# values.yaml
rbac:
  additionalRules:
    - apiGroups: [""]
      resources: [serviceaccounts]
      resourceNames: [tenant-reader]
      verbs: [impersonate]
```

In a `ClusterRole`, `resourceNames` matches the `ServiceAccount` **name** only. The rule above permits `tenant-reader` in every namespace. For a hard namespace boundary, bind a namespaced `Role` with the same rule in each tenant namespace instead; see [Reading parameters as a tenant ServiceAccount](../how-to-guides/reading-parameters-as-a-serviceaccount.md).

## Chart values

The values you are most likely to set:

| Value | Default | Purpose |
|-------|---------|---------|
| `rbac.additionalRules` | `[]` | Extra rules for the operator's `ClusterRole`: the kinds your `Template`s render and read. |
| `rbac.clusterAdmin.enabled` | `false` | Binds the operator to `cluster-admin`. For local development only; never enable it in production. |
| `certManager.enabled` | `true` | Issue the webhook certificate through cert-manager. Disable on clusters without it, and supply the certificate another way. |
| `webhook.certSecretName` | `template-operator-v2-webhook-server-cert` | The `Secret` that holds the webhook certificate. |
| `webhookConfig.annotations`, `webhookService.annotations` | `{}` | Annotations for the `ValidatingWebhookConfiguration` and the webhook `Service`, for example for the OpenShift service-ca operator. |
| `controllerManager.manager.args` | leader election, probes, metrics, webhooks | The operator's [command-line flags](../architecture/architecture.md#command-line-flags). The list replaces the default, so repeat the flags you keep. |
| `controllerManager.manager.resources` | 10m / 64Mi requests, 500m / 128Mi limits | Resources of the operator container. |
| `controllerManager.manager.image.repository`, `.tag` | the released image | The operator image. |
| `controllerManager.replicas` | `1` | Number of pods. Leader election keeps one of them active. |
| `controllerManager.nodeSelector`, `.tolerations`, `.topologySpreadConstraints` | empty | Scheduling. |
| `serviceAccount.create`, `.name`, `.annotations` | `true`, the release's full name, `{}` | The operator's service account. |
| `imagePullSecrets` | `[]` | Pull secrets for the operator image. |
| `extraVolumes`, `extraVolumeMounts`, `extraEnvVars` | `[]` | Extra volumes and environment variables, for example a custom CA bundle for a private chart repository. |

List every value of a chart version with:

```bash
helm show values oci://ghcr.io/stakater/public/charts/template-operator-v2 --version <x.y.z>
```

The chart serves the metrics endpoint on `:8443`; to scrape it, see [Logs and metrics](../architecture/logs-metrics.md#scraping).

## Verifying the install

```bash
kubectl get crds | grep templates.v2.stakater.com
```

Expected output:

```console
templates.templates.v2.stakater.com
templateinstances.templates.v2.stakater.com
```

## Upgrading

The chart ships its CRDs in the `crds/` directory. Helm installs such CRDs once and does **not** change them on `helm upgrade`. A new operator on old CRDs loses the fields the old schema does not know. Apply the CRDs of the new version first, then upgrade the chart:

```bash
helm pull oci://ghcr.io/stakater/public/charts/template-operator-v2 --version <x.y.z> --untar
kubectl apply --server-side --force-conflicts -f template-operator-v2/crds/

helm upgrade template-operator-v2 \
  oci://ghcr.io/stakater/public/charts/template-operator-v2 \
  --version <x.y.z> \
  --namespace template-operator-system \
  -f values.yaml
```

The API is at an alpha version, and behaviour can change between versions. Read [Versioning and compatibility](../reference/versioning-and-compatibility.md) before you upgrade. A cluster that ran release v0.0.8 or earlier also holds rendered resources with an old finalizer, which the operator cleans up; see [Resources rendered by v0.0.8 or earlier](../concepts/lifecycle.md#resources-rendered-by-v008-or-earlier).

## Uninstalling

Delete the `TemplateInstance`s and `Template`s first, while the operator still runs. The operator removes each instance's rendered resources and then its own finalizers. A rendered resource with the deletion policy `Orphan` is released and stays in the cluster:

```bash
kubectl delete templateinstances.templates.v2.stakater.com --all -A
kubectl delete templates.templates.v2.stakater.com --all -A
```

Then remove the chart. The CRDs remain installed (Helm does not delete CRDs created by a chart); remove them if you do not plan to reinstall:

```bash
helm uninstall template-operator-v2 --namespace template-operator-system
kubectl delete crd templates.templates.v2.stakater.com
kubectl delete crd templateinstances.templates.v2.stakater.com
```

!!! warning
    If you uninstall the chart before you delete the `Template`s and `TemplateInstance`s, the CRD deletes hang: the remaining objects keep their finalizers, and no controller is left to remove them. Install the chart again to let the operator finish the cleanup.
