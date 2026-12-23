# Surfacing Status with Outputs

A rendered resource gets values at runtime that the author never wrote — an allocated address, a generated name, a downstream controller's health. [`outputs`](../concepts/outputs.md) lift those back onto the `TemplateInstance`'s status, so a consumer (or another `Template`) can read them from one object instead of querying the rendered resources.

## Scenario 1: expose an allocated LoadBalancer IP

Anna renders a `Service` of type `LoadBalancer` and wants the address the cloud assigns, without running `kubectl get svc` herself.

```yaml
apiVersion: templates.v2.stakater.com/v2alpha1
kind: Template
metadata:
  name: edge-service
  namespace: provider
spec:
  parameters:
    - name: name
      required: true
      exposeInStatus: true   # the output source name below reads it
  targetNamespaces:
    explicit:
      allow:
        literal:
          - consumer-a
  gotemplate: |
    apiVersion: v1
    kind: Service
    metadata:
      name: {{ .parameters.name }}
    spec:
      type: LoadBalancer
      selector:
        app: {{ .parameters.name }}
      ports:
        - port: 80
  outputs:
    - name: endpoint
      from:
        apiVersion: v1
        kind: Service
        name: "{.parameters.name}"      # JSONPath template over the Template context
      fields:
        - name: ip
          jsonPath: "{.status.loadBalancer.ingress[*].ip}"
        - name: clusterIP
          jsonPath: "{.spec.clusterIP}"
```

`exposeInStatus` matters here: under the default `sync.mode: off`, the instance freezes after its first apply and resolves `from.name` from the values recorded in `status.resolvedParameters` (see [Sync](../concepts/sync.md)).

Anna binds it:

```yaml
apiVersion: templates.v2.stakater.com/v2alpha1
kind: TemplateInstance
metadata:
  name: edge-service
  namespace: consumer-a
spec:
  templateRef:
    name: edge-service
    namespace: provider
  parameters:
    - name: name
      value: edge
```

Once the cloud assigns an address, it appears on the instance, keyed by the `Service` name:

```bash
kubectl get templateinstance edge-service -n consumer-a \
  -o jsonpath='{.status.outputs}' | jq .
# { "clusterIP": { "edge": "10.96.12.34" }, "ip": { "edge": "[\"203.0.113.7\"]" } }
```

Until the cloud assigns an address, `ip` resolves to `"[]"` (an empty list). It does not fail the instance.

## Scenario 2: roll up the health of many rendered resources

When one instance renders several resources of a kind, `fromAll` keys an entry per resource, so the instance's status answers "is every one healthy?":

```yaml
  outputs:
    - name: deployments
      fromAll:
        apiVersion: apps/v1
        kind: Deployment
      keyTemplate: "{.metadata.name}"
      fields:
        - name: available
          jsonPath: "{.status.availableReplicas}"
```

```bash
kubectl get templateinstance <name> -n <ns> -o jsonpath='{.status.outputs.available}' | jq .
# { "web": "3", "worker": "1" }
```

## Scenario 3: one entry per element of an array

`forEach` walks an array inside one rendered resource. Here each port of the `Service` gets its own entry, keyed by the port name:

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

```bash
kubectl get templateinstance <name> -n <ns> -o jsonpath='{.status.outputs.targetPort}' | jq .
# { "http": "8080" }
```

The ports need a `name` for this `keyTemplate`. For an array without a natural key, use the position: `keyTemplate: "{.__index}"`.

## Checking that outputs resolved

Outputs never fail the instance. A field that did not resolve is reported on the `OutputsResolved` condition:

```bash
kubectl get templateinstance edge-service -n consumer-a \
  -o jsonpath='{.status.conditions[?(@.type=="OutputsResolved")]}' | jq .
```

```json
{
  "type": "OutputsResolved",
  "status": "False",
  "reason": "OutputResolutionFailed",
  "message": "resolved 1 of 2 output fields; ip: JSONPath evaluation failed: ..."
}
```

This is what a field with the path `{.status.loadBalancer.ingress[0].ip}` reports before the address exists. A value that is not there yet is checked again every 30 seconds. A mistake in the `Template`, such as a malformed JSONPath, stays until the `Template` changes. `status.outputsObservedAt` shows when the values last changed. See [Outputs](../concepts/outputs.md#the-outputsresolved-condition).

## Notes

- An array or object result is JSON-encoded into the status string (`{.status.loadBalancer.ingress[*].ip}` → `'["203.0.113.7"]'`); a scalar is stored as-is.
- A `Secret` may not be an output source, so secret material can never be copied into status.
- An output reads only resources that the instance itself rendered. The operator needs `get`, `list`, and `watch` on those kinds.
- Outputs are for small facts. One value may hold up to 4096 bytes, and one field up to 50 entries; see [limits](../concepts/outputs.md#limits).

## See also

- [Outputs](../concepts/outputs.md) for the full semantics of `from`, `fromAll`, `forEach` and `keyTemplate`.
- [Status](../concepts/status.md) for where outputs sit and the `OutputsResolved` condition.
