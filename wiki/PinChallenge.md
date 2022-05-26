Version The Firebolt JS Manage SDK [Alpha 4]

## Overview
 A module for registering as a provider for a user grant in which the user is prompted for a pin for access to a capability

## OpenRPC
Firebolt APIs are maintained in the [rdkcentral/firebolt-manage-sdk.git](https://github.com/rdkcentral/firebolt-manage-sdk.git) GitHub repository.

You can see this API in the [pinchallenge.json](https://github.com/rdkcentral/firebolt-manage-sdk.git/blob/main/src/modules/pinchallenge.json) OpenRPC JSON-Schema document. 

## Table of Contents
 - [Overview](#overview)
 - [OpenRPC](#openrpc)
 - [Usage](#usage)
 - [Methods](#methods)
    - [listen](#listen)
    - [once](#once)
    - [provide](#provide)
    - [Additional Methods](#additional-methods)    
 - [Events](#events)

    - [Additional Events](#additional-events)
 - [Provider Interfaces](#provider-interfaces)
    - [ChallengeProvider](#challengeprovider)
 - [Schemas](#schemas)
    - [PinChallenge](#pinchallenge)
    - [ChallengeRequestor](#challengerequestor)
    - [PinChallengeProviderRequest](#pinchallengeproviderrequest)
    - [ResultReason](#resultreason)
    - [PinChallengeResult](#pinchallengeresult)

<span></span>

## Usage
To use the PinChallenge module, you can import it into your project from the Firebolt SDK:

```javascript
import { PinChallenge } from '@firebolt-js/manage-sdk'
```


## Methods
### listen
Listen for events from this module.

To listen to a specific event pass the event name as the first parameter:


```typescript
PinChallenge.listen(event: string, (data: any) => void): Promise<bigint>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `event` | `string` | Yes | The event to listen for, see [Events](#events). |
| *callback* | `function` | Yes | A function that will be invoked when the event occurs. |

Promise resolution:

| Type | Description |
|------|-------------|
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `PinChallenge.clear(id)` |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `data` | `any` | Yes | The event data, which depends on which event is firing, see [Events](#events). |

To listen to all events from this module  pass only a callback, without specifying an event name:


```typescript
PinChallenge.listen((event: string, data: any) => void): Promise<bigint>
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
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `PinChallenge.clear(id)` |

See [Listening for events](../../docs/listening-for-events/) for more information and examples.

---

### once
Listen for only one occurance of an event from this module. The callback will be cleared after one event.

To listen to a specific event pass the event name as the first parameter:


```typescript
PinChallenge.once(event: string, (data: any) => void): Promise<bigint>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `event` | `string` | Yes | The event to listen for, see [Events](#events). |
| *callback* | `function` | Yes | A function that will be invoked when the event occurs. |

Promise resolution:

| Type | Description |
|------|-------------|
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `PinChallenge.clear(id)` |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `data` | `any` | Yes | The event data, which depends on which event is firing, see [Events](#events). |

To listen to all events from this module  pass only a callback, without specifying an event name:


```typescript
PinChallenge.once((event: string, data: any) => void): Promise<bigint>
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
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `PinChallenge.clear(id)` |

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



### Additional methods
The following methods are documented as part of a related set of method APIs.

For more information, follow the links under the "Documentation" column.

| JavaScript | RPC | Parameters | Documentation |
|------------|-----|------------|---------------|
| _NA_ | challengeFocus | `()` | [](#) |
| _NA_ | challengeResponse | `(response: ProviderResponse)` | [ChallengeProvider](#challengeprovider) |




## Events



### Additional events
The following events are documented as part of a related set of method APIs.

For more information, follow the links under the "Documentation" column.

| JavaScript | RPC | Payload | Documentation |
|------------|-----|---------|---------------|
| _NA_ | onRequestChallenge | [PinChallengeProviderRequest](#pinchallengeproviderrequest) | [](#) |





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


interface FocusableProviderSession extends ProviderSession {
    focus(): Promise<void>         // Requests that the provider app be moved into focus to prevent a user experience
}

```

### ChallengeProvider
The provider interface for the `xrn:firebolt:capability:usergrant:pinchallenge` capability.

```typescript
interface ChallengeProvider {
	challenge(parameters?: PinChallenge, session?: FocusableProviderSession): Promise<PinChallengeResult>
}

```

Usage:

```typescript
PinChallenge.provide('xrn:firebolt:capability:usergrant:pinchallenge', provider: ChallengeProvider | object)
```

#### challenge

Registers as a provider for when the user should be challenged in order to confirm access to a capability through a pin prompt

```typescript
function challenge(parameters?: PinChallenge, session?: FocusableProviderSession): Promise<PinChallengeResult>
```

Provider methods always have two arguments:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `parameters` | [`PinChallenge`](#pinchallenge) | false |   |
| `session` | `FocusableProviderSession` | false |   |



| Parameters Property    | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `pinSpace` | `'purchase' | 'content'` | true | The pin space that this challenge is for  |
| `capability` | `string` | false | The capability that is gated by a pin challenge  |
| `requestor` | [`ChallengeRequestor`](#challengerequestor) | true |   |


```typescript
type PinChallenge = object
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| [`PinChallengeResult`](#pinchallengeresult) |  |




#### Examples

**Register your app to provide the `xrn:firebolt:capability:usergrant:pinchallenge` capability.**

```javascript
import { PinChallenge } from '@firebolt-js/manage-sdk'

class MyChallengeProvider {

    async challenge(parameters, session) {
        return await Promise.resolve({
            "granted": true,
            "reason": "correctPin"
        })
    }

}

PinChallenge.provide('xrn:firebolt:capability:usergrant:pinchallenge', new MyChallengeProvider())
```

<details>
    <summary>**JSON-RPC**</summary>

**Register to recieve each provider API**

Request:

```json

{
    "id": 1,
    "method": "onRequestChallenge",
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
        "event": "PinChallenge.onRequestChallenge"
    }            
 
}

```



**Asynchronous event to initiate challenge()**

Event Response:

```json
{
    "id": 1,
    "result": {
        "correlationId": "abc",
        "parameters": {
            "capability": "xrn:firebolt:capability:commerce::purchase",
            "requestor": {
                "id": "ReferenceApp",
                "name": "Firebolt Reference App"
            },
            "pinSpace": "purchase"
        }
    }
}
```

**App initiated response to event**

Request:

```json
{
    "id": 2,
    "method": "challengeResponse",
    "params": {
        "response": {
            "correlationId": "abc",
            "result": {
                "granted": true,
                "reason": "correctPin"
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

### PinChallenge


```typescript
type PinChallenge = {
  pinSpace: 'purchase' | 'content'  // The pin space that this challenge is for
  capability?: string               // The capability that is gated by a pin challenge
  requestor: ChallengeRequestor
}
```



---

### ChallengeRequestor


```typescript
type ChallengeRequestor = {
  id: string                 // The id of the app that requested the challenge
  name: string               // The name of the app that requested the challenge
}
```



---

### PinChallengeProviderRequest


```typescript
type PinChallengeProviderRequest = {
  correlationId: string               // The id that was passed in to the event that triggered a provider method to be called
  parameters: PinChallenge
}
```

See also: 

 - [ProviderRequest](./TypesSchema#/definitions/ProviderRequest)

---

### ResultReason


The reason for the result of challenging the user

```typescript
type ResultReason = 'noPinRequired' | 'noPinRequiredWindow' | 'exceededPinFailures' | 'correctPin' | 'cancelled'
```



---

### PinChallengeResult


```typescript
type PinChallengeResult = {
  granted: boolean           // Whether the user succeeded in the pin challenge
  reason: ResultReason       // The reason for the result of challenging the user
}
```



---


