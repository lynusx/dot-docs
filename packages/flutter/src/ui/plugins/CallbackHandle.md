---
title: CallbackHandle
slug: CallbackHandle-class
---

A wrapper for a raw callback handle.

This is the return type for [PluginUtilities.getCallbackHandle].

## 构造函数

### fromRawHandle

```dart
CallbackHandle.fromRawHandle(int _handle)
```

Create an instance using a raw callback handle.

Only values produced by a call to [CallbackHandle.toRawHandle] should be used, otherwise this object will be an invalid handle.

## 实例方法

### toRawHandle

```dart
int toRawHandle()
```

Get the raw callback handle to pass over a [MethodChannel] or [SendPort] (to pass to another [Isolate]).

