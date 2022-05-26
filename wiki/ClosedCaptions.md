Version The Firebolt JS Manage SDK [Alpha 4]

## Overview
 A module for managing closed-captions Settings.

## OpenRPC
Firebolt APIs are maintained in the [rdkcentral/firebolt-manage-sdk.git](https://github.com/rdkcentral/firebolt-manage-sdk.git) GitHub repository.

You can see this API in the [closedcaptions.json](https://github.com/rdkcentral/firebolt-manage-sdk.git/blob/main/src/modules/closedcaptions.json) OpenRPC JSON-Schema document. 

## Table of Contents
 - [Overview](#overview)
 - [OpenRPC](#openrpc)
 - [Usage](#usage)
 - [Methods](#methods)
    - [backgroundColor](#backgroundcolor)
    - [backgroundOpacity](#backgroundopacity)
    - [enabled](#enabled)
    - [fontColor](#fontcolor)
    - [fontEdge](#fontedge)
    - [fontEdgeColor](#fontedgecolor)
    - [fontFamily](#fontfamily)
    - [fontOpacity](#fontopacity)
    - [fontSize](#fontsize)
    - [listen](#listen)
    - [once](#once)
    - [provide](#provide)
    - [textAlign](#textalign)
    - [textAlignVertical](#textalignvertical)
    - [Additional Methods](#additional-methods)    
 - [Events](#events)

    - [Additional Events](#additional-events)
 - [Provider Interfaces](#provider-interfaces)
    - [SettingsProvider](#function toLowerCase() { [native code] })
 - [Schemas](#schemas)
    - [ClosedCaptionsSettingsProviderRequest](#closedcaptionssettingsproviderrequest)

<span></span>

## Usage
To use the ClosedCaptions module, you can import it into your project from the Firebolt SDK:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'
```


## Methods
### backgroundColor
The prefered background color for displaying closed-captions, .



To get the value, call the method with no parameters:


```typescript
function backgroundColor(): Promise<Color>
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| [`Color`](./AccessibiltySchema#/definitions/Color) |  |


**Examples**

Default Example

JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.backgroundColor()
    .then(color => {
        console.log(color)
    })
```
Value of `color`:

```javascript
"#000000"
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.backgroundColor",
  "params": {}
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "#000000"
}
```

</details>





To set the value, pass in the new value as the only parameter:


```typescript
function backgroundColor(value: Color): Promise<void>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `value` | [`Color`](./AccessibiltySchema#/definitions/Color) | true |   |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `void` | Promise resolves with no value when the operation is complete. |

**Examples**




JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.backgroundColor("#000000")
    .then(response => {
        // property value has been set
    })
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.setBackgroundColor",
  "params": {
    "value": "#000000"
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": null
}
```

</details>





To subscribe to notifications when the value changes, pass a function as the only parameter:


```typescript
function backgroundColor(subscriber: (color: Color) => void): Promise<boolean>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `subscriber` | `Function` | Yes | A callback that gets invoked when the value for backgroundColor changes |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `listenerId` | The id of the listener that can be used with ClosedCaptions.clear(listenerId) to unsubscribe |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `color` | [`Color`](./AccessibiltySchema#/definitions/Color) | Yes |   |

**Examples**

Default Example


JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.backgroundColor(color => {
  // property value was changed
  console.log(color)
}).then(listenerId => {
  // you can clear this listener w/ ClosedCaptions.clear(listenerId)
})
```

value of `color`:

```javascript
"#000000"
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.onBackgroundColorChanged",
  "params": {
    "listen": true
  }
}
```

Response:
```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "listening": "true"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "#000000"
}
```

</details>



---


### backgroundOpacity
The prefered opacity for displaying closed-captions backgrounds.



To get the value, call the method with no parameters:


```typescript
function backgroundOpacity(): Promise<Opacity>
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| [`Opacity`](./AccessibiltySchema#/definitions/Opacity) |  |


**Examples**

Default Example

JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.backgroundOpacity()
    .then(opacity => {
        console.log(opacity)
    })
```
Value of `opacity`:

```javascript
100
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.backgroundOpacity",
  "params": {}
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": 100
}
```

</details>





To set the value, pass in the new value as the only parameter:


```typescript
function backgroundOpacity(value: Opacity): Promise<void>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `value` | [`Opacity`](./AccessibiltySchema#/definitions/Opacity) | true |   |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `void` | Promise resolves with no value when the operation is complete. |

**Examples**




JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.backgroundOpacity(100)
    .then(response => {
        // property value has been set
    })
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.setBackgroundOpacity",
  "params": {
    "value": 100
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": null
}
```

</details>





To subscribe to notifications when the value changes, pass a function as the only parameter:


```typescript
function backgroundOpacity(subscriber: (opacity: Opacity) => void): Promise<boolean>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `subscriber` | `Function` | Yes | A callback that gets invoked when the value for backgroundOpacity changes |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `listenerId` | The id of the listener that can be used with ClosedCaptions.clear(listenerId) to unsubscribe |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `opacity` | [`Opacity`](./AccessibiltySchema#/definitions/Opacity) | Yes |   |

**Examples**

Default Example


JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.backgroundOpacity(opacity => {
  // property value was changed
  console.log(opacity)
}).then(listenerId => {
  // you can clear this listener w/ ClosedCaptions.clear(listenerId)
})
```

value of `opacity`:

```javascript
100
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.onBackgroundOpacityChanged",
  "params": {
    "listen": true
  }
}
```

Response:
```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "listening": "true"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": 100
}
```

</details>



---


### enabled
Whether or not closed-captions are enabled.



To get the value, call the method with no parameters:


```typescript
function enabled(): Promise<boolean>
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| `boolean` |  |


**Examples**

Default Example

JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.enabled()
    .then(enabled => {
        console.log(enabled)
    })
```
Value of `enabled`:

```javascript
true
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.enabled",
  "params": {}
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": true
}
```

</details>





To set the value, pass in the new value as the only parameter:


```typescript
function enabled(value: boolean): Promise<void>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `value` | `boolean` | true |   |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `void` | Promise resolves with no value when the operation is complete. |

**Examples**




JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.enabled(true)
    .then(response => {
        // property value has been set
    })
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.setEnabled",
  "params": {
    "value": true
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": null
}
```

</details>





To subscribe to notifications when the value changes, pass a function as the only parameter:


```typescript
function enabled(subscriber: (enabled: boolean) => void): Promise<boolean>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `subscriber` | `Function` | Yes | A callback that gets invoked when the value for enabled changes |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `listenerId` | The id of the listener that can be used with ClosedCaptions.clear(listenerId) to unsubscribe |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `enabled` | `boolean` | Yes |   |

**Examples**

Default Example


JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.enabled(enabled => {
  // property value was changed
  console.log(enabled)
}).then(listenerId => {
  // you can clear this listener w/ ClosedCaptions.clear(listenerId)
})
```

value of `enabled`:

```javascript
true
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.onEnabledChanged",
  "params": {
    "listen": true
  }
}
```

Response:
```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "listening": "true"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": true
}
```

</details>



---


### fontColor
The prefered font color for displaying closed-captions.



To get the value, call the method with no parameters:


```typescript
function fontColor(): Promise<Color>
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| [`Color`](./AccessibiltySchema#/definitions/Color) |  |


**Examples**

Default Example

JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.fontColor()
    .then(color => {
        console.log(color)
    })
```
Value of `color`:

```javascript
"#ffffff"
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.fontColor",
  "params": {}
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "#ffffff"
}
```

</details>





To set the value, pass in the new value as the only parameter:


```typescript
function fontColor(value: Color): Promise<void>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `value` | [`Color`](./AccessibiltySchema#/definitions/Color) | true |   |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `void` | Promise resolves with no value when the operation is complete. |

**Examples**




JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.fontColor("#ffffff")
    .then(response => {
        // property value has been set
    })
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.setFontColor",
  "params": {
    "value": "#ffffff"
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": null
}
```

</details>





To subscribe to notifications when the value changes, pass a function as the only parameter:


```typescript
function fontColor(subscriber: (color: Color) => void): Promise<boolean>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `subscriber` | `Function` | Yes | A callback that gets invoked when the value for fontColor changes |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `listenerId` | The id of the listener that can be used with ClosedCaptions.clear(listenerId) to unsubscribe |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `color` | [`Color`](./AccessibiltySchema#/definitions/Color) | Yes |   |

**Examples**

Default Example


JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.fontColor(color => {
  // property value was changed
  console.log(color)
}).then(listenerId => {
  // you can clear this listener w/ ClosedCaptions.clear(listenerId)
})
```

value of `color`:

```javascript
"#ffffff"
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.onFontColorChanged",
  "params": {
    "listen": true
  }
}
```

Response:
```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "listening": "true"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "#ffffff"
}
```

</details>



---


### fontEdge
The prefered font edge style for displaying closed-captions.



To get the value, call the method with no parameters:


```typescript
function fontEdge(): Promise<FontEdge>
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| [`FontEdge`](./AccessibiltySchema#/definitions/FontEdge) |  |


**Examples**

Default Example

JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.fontEdge()
    .then(edge => {
        console.log(edge)
    })
```
Value of `edge`:

```javascript
"none"
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.fontEdge",
  "params": {}
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "none"
}
```

</details>





To set the value, pass in the new value as the only parameter:


```typescript
function fontEdge(value: FontEdge): Promise<void>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `value` | [`FontEdge`](./AccessibiltySchema#/definitions/FontEdge) | true |   |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `void` | Promise resolves with no value when the operation is complete. |

**Examples**




JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.fontEdge("none")
    .then(response => {
        // property value has been set
    })
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.setFontEdge",
  "params": {
    "value": "none"
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": null
}
```

</details>





To subscribe to notifications when the value changes, pass a function as the only parameter:


```typescript
function fontEdge(subscriber: (edge: FontEdge) => void): Promise<boolean>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `subscriber` | `Function` | Yes | A callback that gets invoked when the value for fontEdge changes |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `listenerId` | The id of the listener that can be used with ClosedCaptions.clear(listenerId) to unsubscribe |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `edge` | [`FontEdge`](./AccessibiltySchema#/definitions/FontEdge) | Yes |   |

**Examples**

Default Example


JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.fontEdge(edge => {
  // property value was changed
  console.log(edge)
}).then(listenerId => {
  // you can clear this listener w/ ClosedCaptions.clear(listenerId)
})
```

value of `edge`:

```javascript
"none"
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.onFontEdgeChanged",
  "params": {
    "listen": true
  }
}
```

Response:
```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "listening": "true"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "none"
}
```

</details>



---


### fontEdgeColor
The prefered font edge color for displaying closed-captions.



To get the value, call the method with no parameters:


```typescript
function fontEdgeColor(): Promise<Color>
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| [`Color`](./AccessibiltySchema#/definitions/Color) |  |


**Examples**

Default Example

JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.fontEdgeColor()
    .then(color => {
        console.log(color)
    })
```
Value of `color`:

```javascript
"#000000"
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.fontEdgeColor",
  "params": {}
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "#000000"
}
```

</details>





To set the value, pass in the new value as the only parameter:


```typescript
function fontEdgeColor(value: Color): Promise<void>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `value` | [`Color`](./AccessibiltySchema#/definitions/Color) | true |   |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `void` | Promise resolves with no value when the operation is complete. |

**Examples**




JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.fontEdgeColor("#000000")
    .then(response => {
        // property value has been set
    })
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.setFontEdgeColor",
  "params": {
    "value": "#000000"
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": null
}
```

</details>





To subscribe to notifications when the value changes, pass a function as the only parameter:


```typescript
function fontEdgeColor(subscriber: (color: Color) => void): Promise<boolean>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `subscriber` | `Function` | Yes | A callback that gets invoked when the value for fontEdgeColor changes |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `listenerId` | The id of the listener that can be used with ClosedCaptions.clear(listenerId) to unsubscribe |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `color` | [`Color`](./AccessibiltySchema#/definitions/Color) | Yes |   |

**Examples**

Default Example


JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.fontEdgeColor(color => {
  // property value was changed
  console.log(color)
}).then(listenerId => {
  // you can clear this listener w/ ClosedCaptions.clear(listenerId)
})
```

value of `color`:

```javascript
"#000000"
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.onFontEdgeColorChanged",
  "params": {
    "listen": true
  }
}
```

Response:
```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "listening": "true"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "#000000"
}
```

</details>



---


### fontFamily
The prefered font family for displaying closed-captions.



To get the value, call the method with no parameters:


```typescript
function fontFamily(): Promise<FontFamily>
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| [`FontFamily`](./AccessibiltySchema#/definitions/FontFamily) |  |


**Examples**

Default Example

JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.fontFamily()
    .then(family => {
        console.log(family)
    })
```
Value of `family`:

```javascript
"Monospace sans-serif"
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.fontFamily",
  "params": {}
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "Monospace sans-serif"
}
```

</details>





To set the value, pass in the new value as the only parameter:


```typescript
function fontFamily(value: FontFamily): Promise<void>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `value` | [`FontFamily`](./AccessibiltySchema#/definitions/FontFamily) | true |   |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `void` | Promise resolves with no value when the operation is complete. |

**Examples**




JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.fontFamily("Monospace sans-serif")
    .then(response => {
        // property value has been set
    })
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.setFontFamily",
  "params": {
    "value": "Monospace sans-serif"
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": null
}
```

</details>





To subscribe to notifications when the value changes, pass a function as the only parameter:


```typescript
function fontFamily(subscriber: (family: FontFamily) => void): Promise<boolean>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `subscriber` | `Function` | Yes | A callback that gets invoked when the value for fontFamily changes |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `listenerId` | The id of the listener that can be used with ClosedCaptions.clear(listenerId) to unsubscribe |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `family` | [`FontFamily`](./AccessibiltySchema#/definitions/FontFamily) | Yes |   |

**Examples**

Default Example


JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.fontFamily(family => {
  // property value was changed
  console.log(family)
}).then(listenerId => {
  // you can clear this listener w/ ClosedCaptions.clear(listenerId)
})
```

value of `family`:

```javascript
"Monospace sans-serif"
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.onFontFamilyChanged",
  "params": {
    "listen": true
  }
}
```

Response:
```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "listening": "true"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "Monospace sans-serif"
}
```

</details>



---


### fontOpacity
The prefered opacity for displaying closed-captions characters.



To get the value, call the method with no parameters:


```typescript
function fontOpacity(): Promise<Opacity>
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| [`Opacity`](./AccessibiltySchema#/definitions/Opacity) |  |


**Examples**

Default Example

JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.fontOpacity()
    .then(opacity => {
        console.log(opacity)
    })
```
Value of `opacity`:

```javascript
100
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.fontOpacity",
  "params": {}
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": 100
}
```

</details>





To set the value, pass in the new value as the only parameter:


```typescript
function fontOpacity(value: Opacity): Promise<void>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `value` | [`Opacity`](./AccessibiltySchema#/definitions/Opacity) | true |   |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `void` | Promise resolves with no value when the operation is complete. |

**Examples**




JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.fontOpacity(100)
    .then(response => {
        // property value has been set
    })
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.setFontOpacity",
  "params": {
    "value": 100
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": null
}
```

</details>





To subscribe to notifications when the value changes, pass a function as the only parameter:


```typescript
function fontOpacity(subscriber: (opacity: Opacity) => void): Promise<boolean>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `subscriber` | `Function` | Yes | A callback that gets invoked when the value for fontOpacity changes |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `listenerId` | The id of the listener that can be used with ClosedCaptions.clear(listenerId) to unsubscribe |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `opacity` | [`Opacity`](./AccessibiltySchema#/definitions/Opacity) | Yes |   |

**Examples**

Default Example


JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.fontOpacity(opacity => {
  // property value was changed
  console.log(opacity)
}).then(listenerId => {
  // you can clear this listener w/ ClosedCaptions.clear(listenerId)
})
```

value of `opacity`:

```javascript
100
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.onFontOpacityChanged",
  "params": {
    "listen": true
  }
}
```

Response:
```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "listening": "true"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": 100
}
```

</details>



---


### fontSize
The prefered font size for displaying closed-captions.



To get the value, call the method with no parameters:


```typescript
function fontSize(): Promise<FontSize>
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| [`FontSize`](./AccessibiltySchema#/definitions/FontSize) |  |


**Examples**

Default Example

JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.fontSize()
    .then(size => {
        console.log(size)
    })
```
Value of `size`:

```javascript
1
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.fontSize",
  "params": {}
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": 1
}
```

</details>





To set the value, pass in the new value as the only parameter:


```typescript
function fontSize(value: FontSize): Promise<void>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `value` | [`FontSize`](./AccessibiltySchema#/definitions/FontSize) | true |   |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `void` | Promise resolves with no value when the operation is complete. |

**Examples**




JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.fontSize(1)
    .then(response => {
        // property value has been set
    })
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.setFontSize",
  "params": {
    "value": 1
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": null
}
```

</details>





To subscribe to notifications when the value changes, pass a function as the only parameter:


```typescript
function fontSize(subscriber: (size: FontSize) => void): Promise<boolean>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `subscriber` | `Function` | Yes | A callback that gets invoked when the value for fontSize changes |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `listenerId` | The id of the listener that can be used with ClosedCaptions.clear(listenerId) to unsubscribe |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `size` | [`FontSize`](./AccessibiltySchema#/definitions/FontSize) | Yes |   |

**Examples**

Default Example


JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.fontSize(size => {
  // property value was changed
  console.log(size)
}).then(listenerId => {
  // you can clear this listener w/ ClosedCaptions.clear(listenerId)
})
```

value of `size`:

```javascript
1
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.onFontSizeChanged",
  "params": {
    "listen": true
  }
}
```

Response:
```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "listening": "true"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": 1
}
```

</details>



---


### listen
Listen for events from this module.

To listen to a specific event pass the event name as the first parameter:


```typescript
ClosedCaptions.listen(event: string, (data: any) => void): Promise<bigint>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `event` | `string` | Yes | The event to listen for, see [Events](#events). |
| *callback* | `function` | Yes | A function that will be invoked when the event occurs. |

Promise resolution:

| Type | Description |
|------|-------------|
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `ClosedCaptions.clear(id)` |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `data` | `any` | Yes | The event data, which depends on which event is firing, see [Events](#events). |

To listen to all events from this module  pass only a callback, without specifying an event name:


```typescript
ClosedCaptions.listen((event: string, data: any) => void): Promise<bigint>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| *callback* | `function` | Yes | A function that will be invoked when the event occurs. The event data depends on which event is firing, see [Events](#events). |


Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `event` | `string` | Yes | The event that has occured listen for, see [Events](#events). |
| `data` | `any` | Yes | The event data, which depends on which event is firing, see [Events](#events). |


Promise resolution:

| Type | Description |
|------|-------------|
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `ClosedCaptions.clear(id)` |

See [Listening for events](../../docs/listening-for-events/) for more information and examples.

---

### once
Listen for only one occurance of an event from this module. The callback will be cleared after one event.

To listen to a specific event pass the event name as the first parameter:


```typescript
ClosedCaptions.once(event: string, (data: any) => void): Promise<bigint>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `event` | `string` | Yes | The event to listen for, see [Events](#events). |
| *callback* | `function` | Yes | A function that will be invoked when the event occurs. |

Promise resolution:

| Type | Description |
|------|-------------|
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `ClosedCaptions.clear(id)` |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `data` | `any` | Yes | The event data, which depends on which event is firing, see [Events](#events). |

To listen to all events from this module  pass only a callback, without specifying an event name:


```typescript
ClosedCaptions.once((event: string, data: any) => void): Promise<bigint>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| *callback* | `function` | Yes | A function that will be invoked when the event occurs. The event data depends on which event is firing, see [Events](#events). |


Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `event` | `string` | Yes | The event that has occured listen for, see [Events](#events). |
| `data` | `any` | Yes | The event data, which depends on which event is firing, see [Events](#events). |


Promise resolution:

| Type | Description |
|------|-------------|
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `ClosedCaptions.clear(id)` |

See [Listening for events](../../docs/listening-for-events/) for more information and examples.

---

### provide

Register to provide a capability from this module.

See [Provider Interfaces](#provider-interfaces), for more info.

```typescript
function provide(provider: object | class): Promise<void>
```

Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `provider` | `object | class` | true | An Object or Class that implements all of the provider interface methods.  |


Promise resolution:

```javascript
void
```



---

### textAlign
The prefered horizontal alignment for displaying closed-captions characters.



To get the value, call the method with no parameters:


```typescript
function textAlign(): Promise<HorizontalAlignment>
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| [`HorizontalAlignment`](./AccessibiltySchema#/definitions/HorizontalAlignment) |  |


**Examples**

Default Example

JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.textAlign()
    .then(opacity => {
        console.log(opacity)
    })
```
Value of `opacity`:

```javascript
"center"
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.textAlign",
  "params": {}
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "center"
}
```

</details>





To set the value, pass in the new value as the only parameter:


```typescript
function textAlign(value: HorizontalAlignment): Promise<void>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `value` | [`HorizontalAlignment`](./AccessibiltySchema#/definitions/HorizontalAlignment) | true |   |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `void` | Promise resolves with no value when the operation is complete. |

**Examples**




JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.textAlign("center")
    .then(response => {
        // property value has been set
    })
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.setTextAlign",
  "params": {
    "value": "center"
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": null
}
```

</details>





To subscribe to notifications when the value changes, pass a function as the only parameter:


```typescript
function textAlign(subscriber: (opacity: HorizontalAlignment) => void): Promise<boolean>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `subscriber` | `Function` | Yes | A callback that gets invoked when the value for textAlign changes |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `listenerId` | The id of the listener that can be used with ClosedCaptions.clear(listenerId) to unsubscribe |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `opacity` | [`HorizontalAlignment`](./AccessibiltySchema#/definitions/HorizontalAlignment) | Yes |   |

**Examples**

Default Example


JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.textAlign(opacity => {
  // property value was changed
  console.log(opacity)
}).then(listenerId => {
  // you can clear this listener w/ ClosedCaptions.clear(listenerId)
})
```

value of `opacity`:

```javascript
"center"
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.onTextAlignChanged",
  "params": {
    "listen": true
  }
}
```

Response:
```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "listening": "true"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "center"
}
```

</details>



---


### textAlignVertical
The prefered horizontal alignment for displaying closed-captions characters.



To get the value, call the method with no parameters:


```typescript
function textAlignVertical(): Promise<VerticalAlignment>
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| [`VerticalAlignment`](./AccessibiltySchema#/definitions/VerticalAlignment) |  |


**Examples**

Default Example

JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.textAlignVertical()
    .then(opacity => {
        console.log(opacity)
    })
```
Value of `opacity`:

```javascript
"middle"
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.textAlignVertical",
  "params": {}
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "middle"
}
```

</details>





To set the value, pass in the new value as the only parameter:


```typescript
function textAlignVertical(value: VerticalAlignment): Promise<void>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `value` | [`VerticalAlignment`](./AccessibiltySchema#/definitions/VerticalAlignment) | true |   |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `void` | Promise resolves with no value when the operation is complete. |

**Examples**




JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.textAlignVertical("middle")
    .then(response => {
        // property value has been set
    })
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.setTextAlignVertical",
  "params": {
    "value": "middle"
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": null
}
```

</details>





To subscribe to notifications when the value changes, pass a function as the only parameter:


```typescript
function textAlignVertical(subscriber: (opacity: VerticalAlignment) => void): Promise<boolean>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `subscriber` | `Function` | Yes | A callback that gets invoked when the value for textAlignVertical changes |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `listenerId` | The id of the listener that can be used with ClosedCaptions.clear(listenerId) to unsubscribe |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `opacity` | [`VerticalAlignment`](./AccessibiltySchema#/definitions/VerticalAlignment) | Yes |   |

**Examples**

Default Example


JavaScript:

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

ClosedCaptions.textAlignVertical(opacity => {
  // property value was changed
  console.log(opacity)
}).then(listenerId => {
  // you can clear this listener w/ ClosedCaptions.clear(listenerId)
})
```

value of `opacity`:

```javascript
"middle"
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "closedcaptions.onTextAlignVerticalChanged",
  "params": {
    "listen": true
  }
}
```

Response:
```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "listening": "true"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "middle"
}
```

</details>



---




### Additional methods
The following methods are documented as part of a related set of method APIs.

For more information, follow the links under the "Documentation" column.

| JavaScript | RPC | Parameters | Documentation |
|------------|-----|------------|---------------|
| _NA_ | setEnabled | `(enabled?: boolean)` | [enabled](#enabled) |
| _NA_ | setFontFamily | `(family?: FontFamily)` | [fontFamily](#fontfamily) |
| _NA_ | setFontSize | `(size?: FontSize)` | [fontSize](#fontsize) |
| _NA_ | setFontColor | `(color?: Color)` | [fontColor](#fontcolor) |
| _NA_ | setFontEdge | `(edge?: FontEdge)` | [fontEdge](#fontedge) |
| _NA_ | setFontEdgeColor | `(color?: Color)` | [fontEdgeColor](#fontedgecolor) |
| _NA_ | setFontOpacity | `(opacity?: Opacity)` | [fontOpacity](#fontopacity) |
| _NA_ | setBackgroundColor | `(color?: Color)` | [backgroundColor](#backgroundcolor) |
| _NA_ | setBackgroundOpacity | `(opacity?: Opacity)` | [backgroundOpacity](#backgroundopacity) |
| _NA_ | setTextAlign | `(opacity?: HorizontalAlignment)` | [textAlign](#textalign) |
| _NA_ | setTextAlignVertical | `(opacity?: VerticalAlignment)` | [textAlignVertical](#textalignvertical) |
| _NA_ | settingsResponse | `(response: ProviderResponse)` | [SettingsProvider](#settingsprovider) |




## Events



### Additional events
The following events are documented as part of a related set of method APIs.

For more information, follow the links under the "Documentation" column.

| JavaScript | RPC | Payload | Documentation |
|------------|-----|---------|---------------|
| _NA_ | onRequestSettings | [ClosedCaptionsSettingsProviderRequest](#closedcaptionssettingsproviderrequest) | [](#) |
| enabledChanged | onEnabledChanged | boolean | [enabled](#enabled) |
| fontFamilyChanged | onFontFamilyChanged | [FontFamily](./AccessibiltySchema#/definitions/FontFamily) | [fontFamily](#fontfamily) |
| fontSizeChanged | onFontSizeChanged | [FontSize](./AccessibiltySchema#/definitions/FontSize) | [fontSize](#fontsize) |
| fontColorChanged | onFontColorChanged | [Color](./AccessibiltySchema#/definitions/Color) | [fontColor](#fontcolor) |
| fontEdgeChanged | onFontEdgeChanged | [FontEdge](./AccessibiltySchema#/definitions/FontEdge) | [fontEdge](#fontedge) |
| fontEdgeColorChanged | onFontEdgeColorChanged | [Color](./AccessibiltySchema#/definitions/Color) | [fontEdgeColor](#fontedgecolor) |
| fontOpacityChanged | onFontOpacityChanged | [Opacity](./AccessibiltySchema#/definitions/Opacity) | [fontOpacity](#fontopacity) |
| backgroundColorChanged | onBackgroundColorChanged | [Color](./AccessibiltySchema#/definitions/Color) | [backgroundColor](#backgroundcolor) |
| backgroundOpacityChanged | onBackgroundOpacityChanged | [Opacity](./AccessibiltySchema#/definitions/Opacity) | [backgroundOpacity](#backgroundopacity) |
| textAlignChanged | onTextAlignChanged | [HorizontalAlignment](./AccessibiltySchema#/definitions/HorizontalAlignment) | [textAlign](#textalign) |
| textAlignVerticalChanged | onTextAlignVerticalChanged | [VerticalAlignment](./AccessibiltySchema#/definitions/VerticalAlignment) | [textAlignVertical](#textalignvertical) |





## Provider Interfaces
Providers are interfaces that your app can implement in order to provide certain capabilties back to the platform.

To register a provider, use the [`provide()`](#provide) method.

Every provider interface method has the following signature:

```typescript
(parameters: object | void, session: ProviderSession) => {}
```

`ProviderSession` has the following interface:

```typescript

interface ProviderSession {
    correlationId(): string        // Returns the correlation id of the current provider session
}


```

### SettingsProvider
The provider interface for the `xrn:firebolt:capability:settings:closedcaptions` capability.

```typescript
interface SettingsProvider {
	settings(parameters?: object, session?: ProviderSession): Promise<ClosedCaptionsSettings>
}

```

Usage:

```typescript
ClosedCaptions.provide('xrn:firebolt:capability:settings:closedcaptions', provider: SettingsProvider | object)
```

#### settings

Dispatches a request for the current closed-captions settings to the closed-captions settings provider.

```typescript
function settings(parameters?: object, session?: ProviderSession): Promise<ClosedCaptionsSettings>
```

Provider methods always have two arguments:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `parameters` | `object` | false |   |
| `session` | `ProviderSession` | false |   |




Promise resolution:

| Type | Description |
| ---- | ----------- |
| [`ClosedCaptionsSettings`](#closedcaptionssettings) |  |




#### Examples

**Register your app to provide the `xrn:firebolt:capability:settings:closedcaptions` capability.**

```javascript
import { ClosedCaptions } from '@firebolt-js/manage-sdk'

class MySettingsProvider {

    async settings(parameters, session) {
        return await Promise.resolve({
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
        })
    }

}

ClosedCaptions.provide('xrn:firebolt:capability:settings:closedcaptions', new MySettingsProvider())
```

<details>
    <summary>**JSON-RPC**</summary>

**Register to recieve each provider API**

Request:

```json

{
    "id": 1,
    "method": "onRequestSettings",
    "params": {
        "listen": true
    }
}

```

Response:

```json

{
    "id": 1,
    "result": {
        "listening": true,
        "event": "ClosedCaptions.onRequestSettings"
    }            
 
}

```



**Asynchronous event to initiate settings()**

Event Response:

```json
{
    "id": 1,
    "result": {
        "correlationId": "123",
        "parameters": null
    }
}
```

**App initiated response to event**

Request:

```json
{
    "id": 2,
    "method": "settingsResponse",
    "params": {
        "response": {
            "correlationId": "123",
            "result": {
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
        }
    }
}
```

Response:

```json
{
    "id": 2,
    "result": true
}
```




</details>




## Schemas

### ClosedCaptionsSettingsProviderRequest


```typescript
type ClosedCaptionsSettingsProviderRequest = {
  correlationId: string                         // The id that was passed in to the event that triggered a provider method to be called
  parameters?: null
}
```

See also: 

 - [ProviderRequest](./TypesSchema#/definitions/ProviderRequest)

---


