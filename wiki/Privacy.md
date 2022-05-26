Version The Firebolt JS Manage SDK [Alpha 4]

## Overview
 A module for managing device settings.

## OpenRPC
Firebolt APIs are maintained in the [rdkcentral/firebolt-manage-sdk.git](https://github.com/rdkcentral/firebolt-manage-sdk.git) GitHub repository.

You can see this API in the [privacy.json](https://github.com/rdkcentral/firebolt-manage-sdk.git/blob/main/src/modules/privacy.json) OpenRPC JSON-Schema document. 

## Table of Contents
 - [Overview](#overview)
 - [OpenRPC](#openrpc)
 - [Usage](#usage)
 - [Methods](#methods)
    - [enableRecommendations](#enablerecommendations)
    - [listen](#listen)
    - [once](#once)
    - [provide](#provide)
    - [rememberWatchedPrograms](#rememberwatchedprograms)
    - [shareWatchHistory](#sharewatchhistory)
    - [Additional Methods](#additional-methods)    
 - [Events](#events)

    - [Additional Events](#additional-events)
 - [Provider Interfaces](#provider-interfaces)
    - [ContentPolicyProvider](#function toLowerCase() { [native code] })
 - [Schemas](#schemas)

<span></span>

## Usage
To use the Privacy module, you can import it into your project from the Firebolt SDK:

```javascript
import { Privacy } from '@firebolt-js/manage-sdk'
```


## Methods
### enableRecommendations
Whether or not to the user has enabled history-based recommendations.



To get the value, call the method with no parameters:


```typescript
function enableRecommendations(): Promise<boolean>
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| `boolean` |  |


**Examples**

Default Example

JavaScript:

```javascript
import { Privacy } from '@firebolt-js/manage-sdk'

Privacy.enableRecommendations(null)
    .then(share => {
        console.log(share)
    })
```
Value of `share`:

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
  "method": "privacy.enableRecommendations",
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
function enableRecommendations(value: boolean): Promise<void>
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
import { Privacy } from '@firebolt-js/manage-sdk'

Privacy.enableRecommendations(true)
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
  "method": "privacy.setEnableRecommendations",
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
function enableRecommendations(subscriber: (share: boolean) => void): Promise<boolean>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `subscriber` | `Function` | Yes | A callback that gets invoked when the value for enableRecommendations changes |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `listenerId` | The id of the listener that can be used with Privacy.clear(listenerId) to unsubscribe |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `share` | `boolean` | Yes |   |

**Examples**

Default Example


JavaScript:

```javascript
import { Privacy } from '@firebolt-js/manage-sdk'

Privacy.enableRecommendations(share => {
  // property value was changed
  console.log(share)
}).then(listenerId => {
  // you can clear this listener w/ Privacy.clear(listenerId)
})
```

value of `share`:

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
  "method": "privacy.onEnableRecommendationsChanged",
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


### listen
Listen for events from this module.

To listen to a specific event pass the event name as the first parameter:


```typescript
Privacy.listen(event: string, (data: any) => void): Promise<bigint>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `event` | `string` | Yes | The event to listen for, see [Events](#events). |
| *callback* | `function` | Yes | A function that will be invoked when the event occurs. |

Promise resolution:

| Type | Description |
|------|-------------|
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `Privacy.clear(id)` |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `data` | `any` | Yes | The event data, which depends on which event is firing, see [Events](#events). |

To listen to all events from this module  pass only a callback, without specifying an event name:


```typescript
Privacy.listen((event: string, data: any) => void): Promise<bigint>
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
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `Privacy.clear(id)` |

See [Listening for events](../../docs/listening-for-events/) for more information and examples.

---

### once
Listen for only one occurance of an event from this module. The callback will be cleared after one event.

To listen to a specific event pass the event name as the first parameter:


```typescript
Privacy.once(event: string, (data: any) => void): Promise<bigint>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `event` | `string` | Yes | The event to listen for, see [Events](#events). |
| *callback* | `function` | Yes | A function that will be invoked when the event occurs. |

Promise resolution:

| Type | Description |
|------|-------------|
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `Privacy.clear(id)` |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `data` | `any` | Yes | The event data, which depends on which event is firing, see [Events](#events). |

To listen to all events from this module  pass only a callback, without specifying an event name:


```typescript
Privacy.once((event: string, data: any) => void): Promise<bigint>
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
| `bigint` | Listener ID to clear the callback method and stop receiving the event, e.g. `Privacy.clear(id)` |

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

### rememberWatchedPrograms
Whether or not to the user has enabled persistence of watch history content.



To get the value, call the method with no parameters:


```typescript
function rememberWatchedPrograms(): Promise<boolean>
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| `boolean` |  |


**Examples**

Default Example

JavaScript:

```javascript
import { Privacy } from '@firebolt-js/manage-sdk'

Privacy.rememberWatchedPrograms(null)
    .then(remember => {
        console.log(remember)
    })
```
Value of `remember`:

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
  "method": "privacy.rememberWatchedPrograms",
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
function rememberWatchedPrograms(value: boolean): Promise<void>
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
import { Privacy } from '@firebolt-js/manage-sdk'

Privacy.rememberWatchedPrograms(true)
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
  "method": "privacy.setRememberWatchedPrograms",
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
function rememberWatchedPrograms(subscriber: (remember: boolean) => void): Promise<boolean>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `subscriber` | `Function` | Yes | A callback that gets invoked when the value for rememberWatchedPrograms changes |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `listenerId` | The id of the listener that can be used with Privacy.clear(listenerId) to unsubscribe |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `remember` | `boolean` | Yes |   |

**Examples**

Default Example


JavaScript:

```javascript
import { Privacy } from '@firebolt-js/manage-sdk'

Privacy.rememberWatchedPrograms(remember => {
  // property value was changed
  console.log(remember)
}).then(listenerId => {
  // you can clear this listener w/ Privacy.clear(listenerId)
})
```

value of `remember`:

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
  "method": "privacy.onRememberWatchedProgramsChanged",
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


### shareWatchHistory
Whether or not the user has enabled app watch history data to be shared with the platform.



To get the value, call the method with no parameters:


```typescript
function shareWatchHistory(): Promise<boolean>
```


Promise resolution:

| Type | Description |
| ---- | ----------- |
| `boolean` |  |


**Examples**

Default Example

JavaScript:

```javascript
import { Privacy } from '@firebolt-js/manage-sdk'

Privacy.shareWatchHistory(null)
    .then(share => {
        console.log(share)
    })
```
Value of `share`:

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
  "method": "privacy.shareWatchHistory",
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
function shareWatchHistory(value: boolean): Promise<void>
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
import { Privacy } from '@firebolt-js/manage-sdk'

Privacy.shareWatchHistory(true)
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
  "method": "privacy.setShareWatchHistory",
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
function shareWatchHistory(subscriber: (share: boolean) => void): Promise<boolean>
```


Parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `subscriber` | `Function` | Yes | A callback that gets invoked when the value for shareWatchHistory changes |

Promise resolution:

| Type | Summary |
| ---- | ------- |
| `listenerId` | The id of the listener that can be used with Privacy.clear(listenerId) to unsubscribe |

Callback parameters:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `share` | `boolean` | Yes |   |

**Examples**

Default Example


JavaScript:

```javascript
import { Privacy } from '@firebolt-js/manage-sdk'

Privacy.shareWatchHistory(share => {
  // property value was changed
  console.log(share)
}).then(listenerId => {
  // you can clear this listener w/ Privacy.clear(listenerId)
})
```

value of `share`:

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
  "method": "privacy.onShareWatchHistoryChanged",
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




### Additional methods
The following methods are documented as part of a related set of method APIs.

For more information, follow the links under the "Documentation" column.

| JavaScript | RPC | Parameters | Documentation |
|------------|-----|------------|---------------|
| _NA_ | setShareWatchHistory | `(appId: string, share?: boolean)` | [shareWatchHistory](#sharewatchhistory) |
| _NA_ | setEnableRecommendations | `(appId: string, share?: boolean)` | [enableRecommendations](#enablerecommendations) |
| _NA_ | setRememberWatchedPrograms | `(appId: string, remember?: boolean)` | [rememberWatchedPrograms](#rememberwatchedprograms) |
| _NA_ | contentPolicyResponse | `(response: ProviderResponse)` | [ContentPolicyProvider](#contentpolicyprovider) |




## Events



### Additional events
The following events are documented as part of a related set of method APIs.

For more information, follow the links under the "Documentation" column.

| JavaScript | RPC | Payload | Documentation |
|------------|-----|---------|---------------|
| _NA_ | onRequestContentPolicy | [ProviderRequest](#providerrequest) | [](#) |
| shareWatchHistoryChanged | onShareWatchHistoryChanged | boolean | [shareWatchHistory](#sharewatchhistory) |
| enableRecommendationsChanged | onEnableRecommendationsChanged | boolean | [enableRecommendations](#enablerecommendations) |
| rememberWatchedProgramsChanged | onRememberWatchedProgramsChanged | boolean | [rememberWatchedPrograms](#rememberwatchedprograms) |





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

### ContentPolicyProvider
The provider interface for the `xrn:firebolt:capability:privacy:content` capability.

```typescript
interface ContentPolicyProvider {
	contentPolicy(parameters?: object, session?: ProviderSession): Promise<ContentPolicy>
}

```

Usage:

```typescript
Privacy.provide('xrn:firebolt:capability:privacy:content', provider: ContentPolicyProvider | object)
```

#### contentPolicy

Request the content privacy settings for a specific app.

```typescript
function contentPolicy(parameters?: object, session?: ProviderSession): Promise<ContentPolicy>
```

Provider methods always have two arguments:

| Param                  | Type                 | Required                 | Summary                 |
| ---------------------- | -------------------- | ------------------------ | ----------------------- |
| `parameters` | `object` | false |   |
| `session` | `ProviderSession` | false |   |




Promise resolution:

| Type | Description |
| ---- | ----------- |
| [`ContentPolicy`](#contentpolicy) |  |




#### Examples

**Register your app to provide the `xrn:firebolt:capability:privacy:content` capability.**

```javascript
import { Privacy } from '@firebolt-js/manage-sdk'

class MyContentPolicyProvider {

    async contentPolicy(parameters, session) {
        return await Promise.resolve({
            "enableRecommendations": true,
            "shareWatchHistory": false,
            "rememberWatchedPrograms": true
        })
    }

}

Privacy.provide('xrn:firebolt:capability:privacy:content', new MyContentPolicyProvider())
```

<details>
    <summary>**JSON-RPC**</summary>

**Register to recieve each provider API**

Request:

```json

{
    "id": 1,
    "method": "onRequestContentPolicy",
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
        "event": "Privacy.onRequestContentPolicy"
    }            
 
}

```



**Asynchronous event to initiate contentPolicy()**

Event Response:

```json
{
    "id": 1,
    "result": {
        "correlationId": "xyz",
        "parameters": null
    }
}
```

**App initiated response to event**

Request:

```json
{
    "id": 2,
    "method": "contentPolicyResponse",
    "params": {
        "response": {
            "correlationId": "xyz",
            "result": {
                "enableRecommendations": true,
                "shareWatchHistory": false,
                "rememberWatchedPrograms": true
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



