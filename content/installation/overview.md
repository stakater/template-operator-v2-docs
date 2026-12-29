# Overview

Template Operator v2 is installed via its Helm chart. The same chart targets vanilla Kubernetes, managed Kubernetes (AKS, EKS, GKE, etc.), and OpenShift.

## Prerequisites

Before installing, make sure you have:

- A Kubernetes cluster (v1.28 or higher), or an OpenShift version built on it. See [Versioning and compatibility](../reference/versioning-and-compatibility.md#kubernetes-version).
- Cluster-admin permissions. Installation creates a `Namespace`, two `CustomResourceDefinitions`, `ClusterRole` / `ClusterRoleBinding` objects, a `ValidatingWebhookConfiguration`, and a `Deployment`.
- `kubectl` (or `oc` for OpenShift).
- `helm` v3.x.
- [cert-manager](https://cert-manager.io/docs/installation/) on the cluster. The chart starts the operator's admission webhook and issues the webhook's TLS certificate through cert-manager. On OpenShift, the service-ca operator can issue it instead; see [Install on OpenShift](./openshift.md#without-cert-manager).

## Custom resources installed

Installation registers two CRDs in the API group `templates.v2.stakater.com`, version `v2alpha1`:

- `templates.templates.v2.stakater.com` (`Template`)
- `templateinstances.templates.v2.stakater.com` (`TemplateInstance`)

## Default namespace

The operator is intended to run in `template-operator-system`. The install command creates this namespace with `--create-namespace`.

## What the operator may do after installation

The chart gives the operator almost no permissions: it can manage its own two kinds and read `Namespace`s. Before a `TemplateInstance` can render anything, grant the operator the kinds your `Template`s render and read. See [Granting permissions to rendered kinds](./kubernetes.md#granting-permissions-to-rendered-kinds).

## Already running Multi-Tenant Operator?

If the cluster runs Stakater's Multi-Tenant Operator (MTO), you do not install this chart directly — MTO can deploy and manage Template Operator v2 for you. Set `components.templateOperatorV2.mode: Managed` in the `IntegrationConfig`, and MTO runs the operator in its own namespace. The guides below are for a standalone install.

## Next steps

Pick the guide that matches your environment:

- [Install on Kubernetes](./kubernetes.md)
- [Install on OpenShift](./openshift.md)
