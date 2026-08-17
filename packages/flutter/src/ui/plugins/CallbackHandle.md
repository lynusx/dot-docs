---
title: CallbackHandle
slug: CallbackHandle-class
---

对一个原始回调句柄的封装。

这是 [PluginUtilities.getCallbackHandle] 的返回类型。

## 构造函数

### fromRawHandle

```dart
CallbackHandle.fromRawHandle(int _handle)
```

使用一个原始回调句柄创建实例。

只应使用通过调用 [CallbackHandle.toRawHandle] 产生的值，否则此对象将是一个无效句柄。

## 实例方法

### toRawHandle

```dart
int toRawHandle()
```

获取用于通过 [MethodChannel] 或 [SendPort] 传递（以传给另一个 [Isolate]）的原始回调句柄。
