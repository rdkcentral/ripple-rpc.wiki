---
title: Network
---
# Network Schema
---
Version The Firebolt JS Manage SDK [Alpha 4]


## JSON-Schema
This document was generated from a JSON-Schema, and is intended to provide a human readable overview and examples of the methods contained in the module.

For the full schema, see the link below.

| Schema |
|--------|
| [network.json](https://github.com/rdkcentral/firebolt-openrpc/blob/feature/badger-parity/src/schemas/network.json) |

## Table of Contents
 
 - Schemas
    - [NetworkType](#networktype)
    - [NetworkStatus](#networkstatus)


## Schemas

### NetworkType

```typescript
type NetworkType = 'wifi' | 'ethernet' | 'none'
```




<details>
  <summary><b>Examples</b></summary>

```json
```

</details>


#### Details

Type of Network connected to the device.


---

### NetworkStatus

```typescript
type NetworkStatus = {
  connection?: boolean     // Connection status to the router.
  interface?: NetworkType  // Type of Network connected to the device.
}
```




<details>
  <summary><b>Examples</b></summary>

```json
```

</details>


#### Details

Current Network status of the device.


---


