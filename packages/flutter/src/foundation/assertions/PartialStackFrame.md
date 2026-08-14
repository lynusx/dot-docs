---
title: PartialStackFrame
slug: PartialStackFrame-class
---

来自某个堆栈帧的部分信息，用于堆栈过滤。

另请参阅：

- [RepetitiveStackFrameFilter]，使用此类来与 [StackFrame] 进行比较。

## 构造函数

### new

```dart
const PartialStackFrame({
  required Pattern package,
  required String className,
  required String method,
})
```

创建一个新的 [PartialStackFrame] 实例。

## 静态属性

### asynchronousSuspension

堆栈跟踪中的一行 `<asynchronous suspension>`。

## 实例属性

### className

该方法所属的类名。

在 Web 平台上，此项会被忽略，因为类名不可用。

在所有平台上，顶层方法应使用空字符串。

### method

此帧行对应的方法名。

在 Web 平台上，私有方法会用 `[]` 包裹。

### package

要匹配的包，例如 `package:flutter/src/foundation/assertions.dart`，或 `dart:ui/window.dart`。

## 实例方法

### matches

```dart
bool matches(StackFrame stackFrame)
```

测试 [StackFrame] 是否与此 [PartialStackFrame] 中的信息匹配。
