---
title: Configure Durable Object sharding
description: Learn how to configure Durable Object sharding for your mesh.
keywords:
  - API Mesh
  - Extensibility
  - GraphQL
  - Integration
  - REST
  - Tools
---

# Configure Durable Object sharding

API Mesh can forward requests from a cold Cloudflare Worker to a Durable Object (DO). The DO serves the request using its initialized mesh. Once a Worker has initialized its own mesh, it serves requests directly.

By default, API Mesh uses one DO target for each mesh and incoming edge location. This is suitable for most meshes, and you do not need to set `doCount` to use the default. Change the count only if representative testing indicates a performance or a DO capacity issue.

## Configure `doCount`

Set the optional `edgeConfig.sharding.doCount` property in `meshConfig`:

```json
{
  "meshConfig": {
    "sources": [
      {
        "name": "Commerce",
        "handler": {
          "graphql": {
            "endpoint": "https://your-store.example.com/graphql"
          }
        }
      }
    ],
    "edgeConfig": {
      "sharding": {
        "doCount": 4
      }
    }
  }
}
```

| Property | Type | Required | Default | Supported values |
| --- | --- | --- | --- | --- |
| `edgeConfig.sharding.doCount` | Integer | No | `1` | `0` through `8`, inclusive |

`edgeConfig`, `sharding`, and `doCount` are optional. Values must be integers from `0` through `8`.

## Update your mesh

Add the `meshConfig.edgeConfig.sharding.doCount` property to your existing mesh configuration file, then [update your mesh](../basic/create-mesh.md#update-an-existing-mesh).

## How sharding works

| Value | Behavior while the Worker is cold |
| --- | --- |
| `0` | No DO forwarding. The Worker initializes the mesh and serves the request itself. Concurrent cold requests in the same Worker share initialization. |
| `1` | Forwards requests to one DO target for that mesh and incoming edge location. This is the default. |
| `2`–`8` | Each forwarded request goes to one randomly selected DO target. A request is not split across DOs, and this random selection does not guarantee an even distribution. |

Requests that reach the same cold DO share its pending mesh-server initialization. Once a Worker has initialized its mesh, it serves requests directly, regardless of the configured count. DO targets are grouped by mesh and incoming edge location, which does not pin their physical placement or reserve warm instances or dedicated CPU.

DOs are not always warm. A forwarded request waits if its selected DO must initialize the mesh, and forwarding adds overhead. Higher counts can introduce additional DO initialization. No count guarantees lower latency for every workload.

Keep the default unless representative tests show that another count better meets your requirements. Compare `0` to evaluate Worker-only execution. Compare higher counts if forwarded traffic overloads one DO. Use the same workload when comparing counts, and distinguish cold-start results from primed-mesh results. See [Performance testing](./performance.md) for guidance on cold starts and priming a mesh before testing.
