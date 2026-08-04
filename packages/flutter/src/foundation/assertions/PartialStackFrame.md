---
title: PartialStackFrame
slug: PartialStackFrame-class
---

Partial information from a stack frame for stack filtering purposes.

See also:

- [RepetitiveStackFrameFilter], which uses this class to compare against [StackFrame]s.

## 构造函数

### new

```dart
const PartialStackFrame({
  required Pattern package,
  required String className,
  required String method,
})
```

Creates a new [PartialStackFrame] instance.

## 静态属性

### asynchronousSuspension
An `<asynchronous suspension>` line in a stack trace.

## 实例属性

### className
The class name for the method.

On web, this is ignored, since class names are not available.

On all platforms, top level methods should use the empty string.

### method
The method name for this frame line.

On web, private methods are wrapped with `[]`.

### package
The package to match, e.g. `package:flutter/src/foundation/assertions.dart`, or `dart:ui/window.dart`.

## 实例方法

### matches

```dart
bool matches(StackFrame stackFrame)
```

Tests whether the [StackFrame] matches the information in this [PartialStackFrame].

