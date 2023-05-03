---
title: Lifecycle
---

# Lifecycle
---
Version Lifecycle 0.0.0-unknown.0

## Table of Contents
   - [Table of Contents](#table-of-contents)
   - [Overview](#overview)
   - [Types](#types)
     - [LifecycleState](#lifecyclestate)
     - [CloseReason](#closereason)


## Overview
 undefined

## Types

### LifecycleState

The application lifecycle state

```typescript
enum LifecycleState {
	INITIALIZING = 'initializing',
	INACTIVE = 'inactive',
	FOREGROUND = 'foreground',
	BACKGROUND = 'background',
	UNLOADING = 'unloading',
	SUSPENDED = 'suspended'
}

```



---

### CloseReason

The application close reason

```typescript
enum CloseReason {
	REMOTE_BUTTON = 'remoteButton',
	USER_EXIT = 'userExit',
	DONE = 'done',
	ERROR = 'error'
}

```



---
