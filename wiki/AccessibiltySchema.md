---
title: Accessibilty
---
# Accessibilty Schema
---
Version The Firebolt JS Manage SDK [Alpha 4]


## JSON-Schema
This document was generated from a JSON-Schema, and is intended to provide a human readable overview and examples of the methods contained in the module.

For the full schema, see the link below.

| Schema |
|--------|
| [accessibilty.json](https://github.com/rdkcentral/firebolt-openrpc/blob/feature/badger-parity/src/schemas/accessibilty.json) |

## Table of Contents
 
 - Schemas
    - [FontFamily](#fontfamily)
    - [FontSize](#fontsize)
    - [FontEdge](#fontedge)
    - [Color](#color)
    - [Opacity](#opacity)
    - [HorizontalAlignment](#horizontalalignment)
    - [VerticalAlignment](#verticalalignment)
    - [ClosedCaptionsStyles](#closedcaptionsstyles)
    - [ClosedCaptionsSettings](#closedcaptionssettings)
    - [VoiceSpeed](#voicespeed)
    - [VoiceGuidanceSettings](#voiceguidancesettings)


## Schemas

### FontFamily

```typescript
type FontFamily = string
```




<details>
  <summary><b>Examples</b></summary>

```json
```

</details>




---

### FontSize

```typescript
type FontSize = number
```




<details>
  <summary><b>Examples</b></summary>

```json
```

</details>




---

### FontEdge

```typescript
type FontEdge = string
```




<details>
  <summary><b>Examples</b></summary>

```json
```

</details>




---

### Color

```typescript
type Color = string
```




<details>
  <summary><b>Examples</b></summary>

```json
```

</details>




---

### Opacity

```typescript
type Opacity = number
```




<details>
  <summary><b>Examples</b></summary>

```json
```

</details>




---

### HorizontalAlignment

```typescript
type HorizontalAlignment = string
```




<details>
  <summary><b>Examples</b></summary>

```json
```

</details>




---

### VerticalAlignment

```typescript
type VerticalAlignment = string
```




<details>
  <summary><b>Examples</b></summary>

```json
```

</details>




---

### ClosedCaptionsStyles

```typescript
type ClosedCaptionsStyles = {
  fontFamily?: string
  fontSize?: number
  fontColor?: string
  fontEdge?: string
  fontEdgeColor?: string
  fontOpacity?: number
  backgroundColor?: string
  backgroundOpacity?: number
  textAlign?: string
  textAlignVertical?: string
}
```




<details>
  <summary><b>Examples</b></summary>

```json
```

</details>


#### Details

The default styles to use when displaying closed-captions


---

### ClosedCaptionsSettings

```typescript
type ClosedCaptionsSettings = {
  enabled: boolean               // Whether or not closed-captions should be enabled by default
  styles: ClosedCaptionsStyles   // The default styles to use when displaying closed-captions
}
```




<details>
  <summary><b>Examples</b></summary>

```json
{
  "enabled": true,
  "styles": {
    "fontFamily": "Monospace sans-serif",
    "fontSize": 1,
    "fontColor": "#ffffff",
    "fontEdge": "none",
    "fontEdgeColor": "#7F7F7F",
    "fontOpacity": 100,
    "backgroundColor": "#000000",
    "backgroundOpacity": 100,
    "textAlign": "center",
    "textAlignVertical": "middle"
  }
}
```

</details>




---

### VoiceSpeed

```typescript
type VoiceSpeed = number
```




<details>
  <summary><b>Examples</b></summary>

```json
```

</details>




---

### VoiceGuidanceSettings

```typescript
type VoiceGuidanceSettings = {
  enabled: boolean              // Whether or not voice guidance should be enabled by default
  speed: number                 // The speed at which voice guidance speech will be read back to the user
}
```




<details>
  <summary><b>Examples</b></summary>

```json
{
  "enabled": true,
  "speed": 2
}
```

</details>




---


