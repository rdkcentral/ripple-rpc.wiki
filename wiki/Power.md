Version The Firebolt JS Manage SDK [Alpha 4]

## Overview
 A module for managing device power state and settings.

## OpenRPC
Firebolt APIs are maintained in the [rdkcentral/firebolt-manage-sdk.git](https://github.com/rdkcentral/firebolt-manage-sdk.git) GitHub repository.

You can see this API in the [power.json](https://github.com/rdkcentral/firebolt-manage-sdk.git/blob/main/src/modules/power.json) OpenRPC JSON-Schema document. 

## Table of Contents
 - [Overview](#overview)
 - [OpenRPC](#openrpc)
 - [Usage](#usage)
 - [Methods](#methods)
    - [autoStandby](#autostandby)
    - [listen](#listen)
    - [motionEnabledWhileSuspended](#motionenabledwhilesuspended)
    - [networkEnabledWhileSuspended](#networkenabledwhilesuspended)
    - [once](#once)
    - [sleep](#sleep)
    - [state](#state)

 - [Events](#events)



 - [Schemas](#schemas)
    - [PowerState](#powerstate)
    - [ActiveEvent](#activeevent)
    - [StandbyEvent](#standbyevent)
    - [ResumeEvent](#resumeevent)
    - [SuspendEvent](#suspendevent)
    - [InactivityCancelledEvent](#inactivitycancelledevent)

<span></span>

## Usage
To use the Power module, you can import it into your project from the Firebolt SDK:

```javascript
import { Power } from '@firebolt-js/manage-sdk'
```


## Methods
### autoStandby

Set whether or not this device is set to go to active-standby when it's idle, e.g. for enabling a 'Store Mode'.

```typescript
function autoStandby(auto?: boolean): Promise<boolean>
```

Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `auto` | `boolean` | false |   |


Promise resolution:

| Type | Description |
| ---- | ----------- |
| `boolean` |  |


**Examples**

Turn on auto-standby

JavaScript:

```javascript
import { Power } from '@firebolt-js/manage-sdk'

Power.autoStandby(true)
    .then(success => {
        console.log(success)
    })
```
Value of `success`:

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
  "method": "power.autoStandby",
  "params": {
    "auto": true
  }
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

<details>
    <summary>More examples...</summary>
Turn off auto-standby

JavaScript:

```javascript
import { Power } from '@firebolt-js/manage-sdk'

Power.autoStandby(false)
    .then(success => {
        console.log(success)
    })
```
Value of `success`:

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
  "method": "power.autoStandby",
  "params": {
    "auto": false
  }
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

Check value of auto-standby

JavaScript:

```javascript
import { Power } from '@firebolt-js/manage-sdk'

Power.autoStandby(null)
    .then(success => {
        console.log(success)
    })
```
Value of `success`:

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
  "method": "power.autoStandby",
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

</details>



---

### listen
Listen for events from this module.

To listen to a specific event pass the event name as the first parameter:


```typescript
Power.listen(event: string, (data: any) => void): Promise<bigint>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `event` | `string` | Yes | The event to listen for, see [Events](#events). |
| *callback* | `function` | Yes | A function that will be invoked when the event occurs. |

Promise resolution:

| Type | Description |
|------|-------------|
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `Power.clear(id)` |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `data` | `any` | Yes | The event data, which depends on which event is firing, see [Events](#events). |

To listen to all events from this module  pass only a callback, without specifying an event name:


```typescript
Power.listen((event: string, data: any) => void): Promise<bigint>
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
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `Power.clear(id)` |

See [Listening for events](../../docs/listening-for-events/) for more information and examples.

---

### motionEnabledWhileSuspended

Set whether or not motion-detection will remain enabled when the device is suspended.

```typescript
function motionEnabledWhileSuspended(enabled?: boolean): Promise<boolean>
```

Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `enabled` | `boolean` | false |   |


Promise resolution:

| Type | Description |
| ---- | ----------- |
| `boolean` |  |


**Examples**

Turn on motion-detection during suspended

JavaScript:

```javascript
import { Power } from '@firebolt-js/manage-sdk'

Power.motionEnabledWhileSuspended(true)
    .then(success => {
        console.log(success)
    })
```
Value of `success`:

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
  "method": "power.motionEnabledWhileSuspended",
  "params": {
    "enabled": true
  }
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

<details>
    <summary>More examples...</summary>
Turn off motion-detection during suspended

JavaScript:

```javascript
import { Power } from '@firebolt-js/manage-sdk'

Power.motionEnabledWhileSuspended(false)
    .then(success => {
        console.log(success)
    })
```
Value of `success`:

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
  "method": "power.motionEnabledWhileSuspended",
  "params": {
    "enabled": false
  }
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

Check value of motion-detection during suspended

JavaScript:

```javascript
import { Power } from '@firebolt-js/manage-sdk'

Power.motionEnabledWhileSuspended(null)
    .then(success => {
        console.log(success)
    })
```
Value of `success`:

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
  "method": "power.motionEnabledWhileSuspended",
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

</details>



---

### networkEnabledWhileSuspended

Set whether or not the network will remain enabled when the device is suspended.

```typescript
function networkEnabledWhileSuspended(enabled?: boolean): Promise<boolean>
```

Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `enabled` | `boolean` | false |   |


Promise resolution:

| Type | Description |
| ---- | ----------- |
| `boolean` |  |


**Examples**

Turn on network during suspended

JavaScript:

```javascript
import { Power } from '@firebolt-js/manage-sdk'

Power.networkEnabledWhileSuspended(true)
    .then(success => {
        console.log(success)
    })
```
Value of `success`:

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
  "method": "power.networkEnabledWhileSuspended",
  "params": {
    "enabled": true
  }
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

<details>
    <summary>More examples...</summary>
Turn off network during suspended

JavaScript:

```javascript
import { Power } from '@firebolt-js/manage-sdk'

Power.networkEnabledWhileSuspended(false)
    .then(success => {
        console.log(success)
    })
```
Value of `success`:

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
  "method": "power.networkEnabledWhileSuspended",
  "params": {
    "enabled": false
  }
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

Check value of network during suspended

JavaScript:

```javascript
import { Power } from '@firebolt-js/manage-sdk'

Power.networkEnabledWhileSuspended(null)
    .then(success => {
        console.log(success)
    })
```
Value of `success`:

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
  "method": "power.networkEnabledWhileSuspended",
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

</details>



---

### once
Listen for only one occurance of an event from this module. The callback will be cleared after one event.

To listen to a specific event pass the event name as the first parameter:


```typescript
Power.once(event: string, (data: any) => void): Promise<bigint>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `event` | `string` | Yes | The event to listen for, see [Events](#events). |
| *callback* | `function` | Yes | A function that will be invoked when the event occurs. |

Promise resolution:

| Type | Description |
|------|-------------|
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `Power.clear(id)` |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `data` | `any` | Yes | The event data, which depends on which event is firing, see [Events](#events). |

To listen to all events from this module  pass only a callback, without specifying an event name:


```typescript
Power.once((event: string, data: any) => void): Promise<bigint>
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
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `Power.clear(id)` |

See [Listening for events](../../docs/listening-for-events/) for more information and examples.

---

### sleep

Request that the device transition to the active-standby state, presumably from the active state.

```typescript
function sleep(): Promise<boolean>
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| `boolean` |  |


**Examples**

Request the device to sleep

JavaScript:

```javascript
import { Power } from '@firebolt-js/manage-sdk'

Power.sleep()
    .then(success => {
        console.log(success)
    })
```
Value of `success`:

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
  "method": "power.sleep",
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




---

### state

Get the current power state. This function is **synchronous**.

```typescript
function state(): PowerState
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| [`PowerState`](#powerstate) | Device power states. Note that 'suspended' is not included, because it's impossible for app code to be running during that state. |


**Examples**

Default Example

JavaScript:

```javascript
import { Power } from ''

const state = Power.state()
console.log(state)
```
Value of `state`:

```javascript
"active"
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "power.state",
  "params": {}
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "active"
}
```

</details>




---






## Events

### active
Listen for when the device is put into the active power state.


See also: [listen()](#listen), [once()](#listen), [clear()](#listen).

Event value:

| Type | Description |
| ---- | ----------- |
| [`ActiveEvent`](#activeevent) |  |


**Examples**

Default Example:

JavaScript:

```javascript
import { Power } from '@firebolt-js/sdk'

Power.listen('active', value => {
  console.log(value)
})
```
Value of `value`

```javascript
{
  "event": "Power.onActive",
  "listening": true
}
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "power.onActive",
  "params": {
    "listen": true
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "event": "Power.onActive",
    "listening": true
  }
}
```

</details>



---

### activeStandby
Listen for when the device is moved from active to active-standby.


See also: [listen()](#listen), [once()](#listen), [clear()](#listen).

Event value:

| Type | Description |
| ---- | ----------- |
| [`StandbyEvent`](#standbyevent) |  |


**Examples**

Default Example:

JavaScript:

```javascript
import { Power } from '@firebolt-js/sdk'

Power.listen('activeStandby', value => {
  console.log(value)
})
```
Value of `value`

```javascript
{
  "event": "Power.onActiveStandby",
  "listening": true
}
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "power.onActiveStandby",
  "params": {
    "listen": true
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "event": "Power.onActiveStandby",
    "listening": true
  }
}
```

</details>



---

### inactivity
Listen for when the device has become idle, and will be moved from active, to active-standby. This will fire with enough time to prompt the user to cancel.


See also: [listen()](#listen), [once()](#listen), [clear()](#listen).

Event value:

```javascript
void
```

**Examples**

Default Example:

JavaScript:

```javascript
import { Power } from '@firebolt-js/sdk'

Power.listen('inactivity', value => {
  console.log(value)
})
```
Value of `value`

```javascript
{
  "event": "Power.onInactivity",
  "listening": true
}
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "power.onInactivity",
  "params": {
    "listen": true
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "event": "Power.onInactivity",
    "listening": true
  }
}
```

</details>



---

### inactivityCancelled
Listen for when the something happens to invalidate the previous inactivity state.


See also: [listen()](#listen), [once()](#listen), [clear()](#listen).

Event value:

| Type | Description |
| ---- | ----------- |
| [`InactivityCancelledEvent`](#inactivitycancelledevent) |  |


**Examples**

Default Example:

JavaScript:

```javascript
import { Power } from '@firebolt-js/sdk'

Power.listen('inactivityCancelled', value => {
  console.log(value)
})
```
Value of `value`

```javascript
{
  "event": "Power.onInactivityCancelled",
  "listening": true
}
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "power.onInactivityCancelled",
  "params": {
    "listen": true
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "event": "Power.onInactivityCancelled",
    "listening": true
  }
}
```

</details>



---

### powerOn
Listen for when the device is powered up.


See also: [listen()](#listen), [once()](#listen), [clear()](#listen).

Event value:

```javascript
void
```

**Examples**

Default Example:

JavaScript:

```javascript
import { Power } from '@firebolt-js/sdk'

Power.listen('powerOn', value => {
  console.log(value)
})
```
Value of `value`

```javascript
{
  "event": "Power.onPowerOn",
  "listening": true
}
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "power.onPowerOn",
  "params": {
    "listen": true
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "event": "Power.onPowerOn",
    "listening": true
  }
}
```

</details>



---

### resumedFromSuspended
Listen for when the device is woken from a suspended state.


See also: [listen()](#listen), [once()](#listen), [clear()](#listen).

Event value:

| Type | Description |
| ---- | ----------- |
| [`ResumeEvent`](#resumeevent) |  |


**Examples**

Default Example:

JavaScript:

```javascript
import { Power } from '@firebolt-js/sdk'

Power.listen('resumedFromSuspended', value => {
  console.log(value)
})
```
Value of `value`

```javascript
{
  "event": "Power.onResumeFromSuspend",
  "listening": true
}
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "power.onResumedFromSuspended",
  "params": {
    "listen": true
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "event": "Power.onResumeFromSuspend",
    "listening": true
  }
}
```

</details>



---

### suspendPending
Listen for when the device will be suspended from the active-standby state. CPU excution will cease shortly after this event.


See also: [listen()](#listen), [once()](#listen), [clear()](#listen).

Event value:

| Type | Description |
| ---- | ----------- |
| [`SuspendEvent`](#suspendevent) |  |


**Examples**

Default Example:

JavaScript:

```javascript
import { Power } from '@firebolt-js/sdk'

Power.listen('suspendPending', value => {
  console.log(value)
})
```
Value of `value`

```javascript
{
  "event": "Power.onSuspendPending",
  "listening": true
}
```


<details>
  <summary>JSON-RPC:</summary>

Request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "power.onSuspendPending",
  "params": {
    "listen": true
  }
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "event": "Power.onSuspendPending",
    "listening": true
  }
}
```

</details>



---









## Schemas

### PowerState


Device power states. Note that 'suspended' is not included, because it's impossible for app code to be running during that state.

```typescript
type PowerState = 'active' | 'activeStandby'
```



---

### ActiveEvent


```typescript
type ActiveEvent = {
  reason: 'firstPowerOn' | 'powerOn' | 'rcu' | 'frontPanel' | 'hdmiCec' | 'dial' | 'motion' | 'farFieldVoice'
}
```



---

### StandbyEvent


```typescript
type StandbyEvent = {
  reason: 'inactivity' | 'rcu' | 'frontPanel' | 'hdmiCec' | 'dial' | 'farFieldVoice' | 'ux'
}
```



---

### ResumeEvent


```typescript
type ResumeEvent = {
  reason: 'system' | 'rcu' | 'frontPanel' | 'hdmiCec' | 'dial' | 'motion' | 'farFieldVoice'
}
```



---

### SuspendEvent


```typescript
type SuspendEvent = {
  reason: 'powerOn' | 'rcu' | 'frontPanel'
}
```



---

### InactivityCancelledEvent


```typescript
type InactivityCancelledEvent = {
  reason: 'rcu' | 'frontPanel' | 'farFieldVoice' | 'dial' | 'hdmiCec' | 'motion'
}
```



---


