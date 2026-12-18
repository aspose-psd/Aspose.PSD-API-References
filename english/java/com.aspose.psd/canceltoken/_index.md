---
title: CancelToken
second_title: Aspose.PSD for Java API Reference
description: A lightweight cancellation token implementation used throughout the library.
type: docs
weight: 16
url: /java/com.aspose.psd/canceltoken/
---

**Inheritance:**
java.lang.Object
```
public final class CancelToken
```

A lightweight cancellation token implementation used throughout the library. Used for support of .NET Framework 2.0, Python and Java It provides a subset of the functionality of \{@link \#\#System\#Threading\}.
## Constructors

| Constructor | Description |
| --- | --- |
| [CancelToken()](#CancelToken--) | Initializes a new instance of the [CancelToken](../../com.aspose.psd/canceltoken) class. |
## Methods

| Method | Description |
| --- | --- |
| [cancel()](#cancel--) | Requests cancellation. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCancelEnvironment()](#getCancelEnvironment--) | Gives additional information for users when exception thrown |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [isCancellationRequested()](#isCancellationRequested--) | Gets a value indicating whether cancellation has been requested. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCancelEnvironment(String value)](#setCancelEnvironment-java.lang.String-) | Gives additional information for users when exception thrown |
| [throwIfCancellationRequested()](#throwIfCancellationRequested--) | Throws an OperationCanceledException if cancellation has been requested. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### CancelToken() {#CancelToken--}
```
public CancelToken()
```


Initializes a new instance of the [CancelToken](../../com.aspose.psd/canceltoken) class. The token is not cancelled by default.

### cancel() {#cancel--}
```
public final void cancel()
```


Requests cancellation.

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getCancelEnvironment() {#getCancelEnvironment--}
```
public final String getCancelEnvironment()
```


Gives additional information for users when exception thrown

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isCancellationRequested() {#isCancellationRequested--}
```
public final boolean isCancellationRequested()
```


Gets a value indicating whether cancellation has been requested.

**Returns:**
boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setCancelEnvironment(String value) {#setCancelEnvironment-java.lang.String-}
```
public final void setCancelEnvironment(String value)
```


Gives additional information for users when exception thrown

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String |  |

### throwIfCancellationRequested() {#throwIfCancellationRequested--}
```
public final void throwIfCancellationRequested()
```


Throws an OperationCanceledException if cancellation has been requested.

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final void wait(long arg0)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

