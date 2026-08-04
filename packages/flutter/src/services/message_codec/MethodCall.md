---
title: MethodCall
slug: MethodCall-class
---

A command object representing the invocation of a named method.

## 构造函数

### new

```dart
const MethodCall(String method, [dynamic arguments])
```

Creates a [MethodCall] representing the invocation of [method] with the specified [arguments].

## 实例属性

### arguments
The arguments for the method.

Must be a valid value for the [MethodCodec] used.

This property is `dynamic`, which means type-checking is skipped when accessing this property. To minimize the risk of type errors at runtime, the value should be cast to `Object?` when accessed.

### method
The name of the method to be called.

