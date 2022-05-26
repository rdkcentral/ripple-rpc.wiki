Version The Firebolt JS Manage SDK [Alpha 4]

## Overview
 A module for registering an app that provides keyboard UI to Firebolt

## OpenRPC
Firebolt APIs are maintained in the [rdkcentral/firebolt-manage-sdk.git](https://github.com/rdkcentral/firebolt-manage-sdk.git) GitHub repository.

You can see this API in the [keyboard.json](https://github.com/rdkcentral/firebolt-manage-sdk.git/blob/main/src/modules/keyboard.json) OpenRPC JSON-Schema document. 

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
    - [KeyboardInputProvider](#keyboardinputprovider)
 - [Schemas](#schemas)
    - [KeyboardType](#keyboardtype)
    - [KeyboardParameters](#keyboardparameters)
    - [KeyboardProviderRequest](#keyboardproviderrequest)
    - [KeyboardResult](#keyboardresult)

<span></span>

## Usage
To use the Keyboard module, you can import it into your project from the Firebolt SDK:

```javascript
import { Keyboard } from '@firebolt-js/manage-sdk'
```


## Methods
### listen
Listen for events from this module.

To listen to a specific event pass the event name as the first parameter:


```typescript
Keyboard.listen(event: string, (data: any) => void): Promise<bigint>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `event` | `string` | Yes | The event to listen for, see [Events](#events). |
| *callback* | `function` | Yes | A function that will be invoked when the event occurs. |

Promise resolution:

| Type | Description |
|------|-------------|
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `Keyboard.clear(id)` |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `data` | `any` | Yes | The event data, which depends on which event is firing, see [Events](#events). |

To listen to all events from this module  pass only a callback, without specifying an event name:


```typescript
Keyboard.listen((event: string, data: any) => void): Promise<bigint>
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
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `Keyboard.clear(id)` |

See [Listening for events](../../docs/listening-for-events/) for more information and examples.

---

### once
Listen for only one occurance of an event from this module. The callback will be cleared after one event.

To listen to a specific event pass the event name as the first parameter:


```typescript
Keyboard.once(event: string, (data: any) => void): Promise<bigint>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `event` | `string` | Yes | The event to listen for, see [Events](#events). |
| *callback* | `function` | Yes | A function that will be invoked when the event occurs. |

Promise resolution:

| Type | Description |
|------|-------------|
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `Keyboard.clear(id)` |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `data` | `any` | Yes | The event data, which depends on which event is firing, see [Events](#events). |

To listen to all events from this module  pass only a callback, without specifying an event name:


```typescript
Keyboard.once((event: string, data: any) => void): Promise<bigint>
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
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `Keyboard.clear(id)` |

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
| _NA_ | standardFocus | `()` | [](#) |
| _NA_ | passwordFocus | `()` | [](#) |
| _NA_ | emailFocus | `()` | [](#) |
| _NA_ | standardResponse | `(response: ProviderResponse)` | [KeyboardInputProvider](#keyboardinputprovider) |
| _NA_ | passwordResponse | `(response: ProviderResponse)` | [KeyboardInputProvider](#keyboardinputprovider) |
| _NA_ | emailResponse | `(response: ProviderResponse)` | [KeyboardInputProvider](#keyboardinputprovider) |




## Events



### Additional events
The following events are documented as part of a related set of method APIs.

For more information, follow the links under the "Documentation" column.

| JavaScript | RPC | Payload | Documentation |
|------------|-----|---------|---------------|
| _NA_ | onRequestStandard | [KeyboardProviderRequest](#keyboardproviderrequest) | [](#) |
| _NA_ | onRequestPassword | [KeyboardProviderRequest](#keyboardproviderrequest) | [](#) |
| _NA_ | onRequestEmail | [KeyboardProviderRequest](#keyboardproviderrequest) | [](#) |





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

### KeyboardInputProvider
The provider interface for the `xrn:firebolt:capability:input:keyboard` capability.

```typescript
interface KeyboardInputProvider {
	standard(parameters?: KeyboardParameters, session?: FocusableProviderSession): Promise<KeyboardResult>
	password(parameters?: KeyboardParameters, session?: FocusableProviderSession): Promise<KeyboardResult>
	email(parameters?: KeyboardParameters, session?: FocusableProviderSession): Promise<KeyboardResult>
}

```

Usage:

```typescript
Keyboard.provide('xrn:firebolt:capability:input:keyboard', provider: KeyboardInputProvider | object)
```

#### standard

Registers as a provider for when the user should be shown a standard keyboard.

```typescript
function standard(parameters?: KeyboardParameters, session?: FocusableProviderSession): Promise<KeyboardResult>
```

Provider methods always have two arguments:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `parameters` | [`KeyboardParameters`](#keyboardparameters) | false |   |
| `session` | `FocusableProviderSession` | false |   |



| Parameters Property    | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `message` | `string` | true | The message to display to the user so the user knows what they are entering  |


```typescript
type KeyboardParameters = {
  message: string            // The message to display to the user so the user knows what they are entering
}
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| [`KeyboardResult`](#keyboardresult) |  |


#### password

Registers as a provider for when the user should be shown a password keyboard, with dots for each character entered.

```typescript
function password(parameters?: KeyboardParameters, session?: FocusableProviderSession): Promise<KeyboardResult>
```

Provider methods always have two arguments:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `parameters` | [`KeyboardParameters`](#keyboardparameters) | false |   |
| `session` | `FocusableProviderSession` | false |   |



| Parameters Property    | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `message` | `string` | true | The message to display to the user so the user knows what they are entering  |


```typescript
type KeyboardParameters = {
  message: string            // The message to display to the user so the user knows what they are entering
}
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| [`KeyboardResult`](#keyboardresult) |  |


#### email

Registers as a provider for when the user should be shown a keyboard optimized for email address entry.

```typescript
function email(parameters?: KeyboardParameters, session?: FocusableProviderSession): Promise<KeyboardResult>
```

Provider methods always have two arguments:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `parameters` | [`KeyboardParameters`](#keyboardparameters) | false |   |
| `session` | `FocusableProviderSession` | false |   |



| Parameters Property    | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `message` | `string` | true | The message to display to the user so the user knows what they are entering  |


```typescript
type KeyboardParameters = {
  message: string            // The message to display to the user so the user knows what they are entering
}
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| [`KeyboardResult`](#keyboardresult) |  |




#### Examples

**Register your app to provide the `xrn:firebolt:capability:input:keyboard` capability.**

```javascript
import { Keyboard } from '@firebolt-js/manage-sdk'

class MyKeyboardInputProvider {

    async standard(parameters, session) {
        return await Promise.resolve({
            "text": "username"
        })
    }

    async password(parameters, session) {
        return await Promise.resolve({
            "text": "password"
        })
    }

    async email(parameters, session) {
        return await Promise.resolve({
            "text": "email@address.com"
        })
    }

}

Keyboard.provide('xrn:firebolt:capability:input:keyboard', new MyKeyboardInputProvider())
```

<details>
    <summary>**JSON-RPC**</summary>

**Register to recieve each provider API**

Request:

```json

{
    "id": 1,
    "method": "onRequestStandard",
    "params": {
        "listen": true
    }
}

{
    "id": 2,
    "method": "onRequestPassword",
    "params": {
        "listen": true
    }
}

{
    "id": 3,
    "method": "onRequestEmail",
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
        "event": "Keyboard.onRequestStandard"
    }            
 
}

{
    "id": 2,
    "result": {
        "listening": true,
        "event": "Keyboard.onRequestPassword"
    }            
 
}

{
    "id": 3,
    "result": {
        "listening": true,
        "event": "Keyboard.onRequestEmail"
    }            
 
}

```



**Asynchronous event to initiate standard()**

Event Response:

```json
{
    "id": 1,
    "result": {
        "correlationId": "abc",
        "parameters": {
            "message": "Enter your user name."
        }
    }
}
```

**App initiated response to event**

Request:

```json
{
    "id": 4,
    "method": "standardResponse",
    "params": {
        "response": {
            "correlationId": "abc",
            "result": {
                "text": "username"
            }
        }
    }
}
```

Response:

```json
{
    "id": 4,
    "result": true
}
```



**Asynchronous event to initiate password()**

Event Response:

```json
{
    "id": 2,
    "result": {
        "correlationId": "abc",
        "parameters": {
            "message": "Enter your user name."
        }
    }
}
```

**App initiated response to event**

Request:

```json
{
    "id": 5,
    "method": "passwordResponse",
    "params": {
        "response": {
            "correlationId": "abc",
            "result": {
                "text": "password"
            }
        }
    }
}
```

Response:

```json
{
    "id": 5,
    "result": true
}
```



**Asynchronous event to initiate email()**

Event Response:

```json
{
    "id": 3,
    "result": {
        "correlationId": "abc",
        "parameters": {
            "message": "Enter your user name."
        }
    }
}
```

**App initiated response to event**

Request:

```json
{
    "id": 6,
    "method": "emailResponse",
    "params": {
        "response": {
            "correlationId": "abc",
            "result": {
                "text": "email@address.com"
            }
        }
    }
}
```

Response:

```json
{
    "id": 6,
    "result": true
}
```




</details>




## Schemas

### KeyboardType


The type of keyboard to show to the user

```typescript
type KeyboardType = 'standard' | 'email' | 'password'
```



---

### KeyboardParameters


```typescript
type KeyboardParameters = {
  message: string            // The message to display to the user so the user knows what they are entering
}
```



---

### KeyboardProviderRequest


```typescript
type KeyboardProviderRequest = {
  correlationId: string           // An id to correlate the provider response with this request
  parameters: KeyboardParameters
}
```



---

### KeyboardResult


```typescript
type KeyboardResult = {
  text: string           // The text the user entered into the keyboard
  canceled?: boolean     // Whether the user canceled entering text before they were finished typing on the keyboard
}
```



---


