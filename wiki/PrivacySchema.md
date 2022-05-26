---
title: Privacy
---
# Privacy Schema
---
Version The Firebolt JS Manage SDK [Alpha 4]


## JSON-Schema
This document was generated from a JSON-Schema, and is intended to provide a human readable overview and examples of the methods contained in the module.

For the full schema, see the link below.

| Schema |
|--------|
| [privacy.json](https://github.com/rdkcentral/firebolt-openrpc/blob/feature/badger-parity/src/schemas/privacy.json) |

## Table of Contents
 
 - Schemas
    - [ContentPolicy](#contentpolicy)


## Schemas

### ContentPolicy

```typescript
type ContentPolicy = {
  enableRecommendations: boolean    // Whether or not to the user has enabled history-based recommendations
  shareWatchHistory: boolean        // Whether or not the user has enabled app watch history data to be shared with the platform
  rememberWatchedPrograms: boolean  // Whether or not the user has enabled watch history
}
```




<details>
  <summary><b>Examples</b></summary>

```json
{
  "enableRecommendations": true,
  "shareWatchHistory": false,
  "rememberWatchedPrograms": true
}
```

</details>




---


