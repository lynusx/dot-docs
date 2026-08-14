---
title: StackFrame
slug: StackFrame-class
---

堆栈跟踪中一帧的对象化表示。

{@tool snippet}

以下示例从当前的 [StackTrace] 创建一个可遍历的、已解析的 [StackFrame] 对象列表。

```dart
final List<StackFrame> currentFrames = StackFrame.fromStackTrace(StackTrace.current);
```

{@end-tool}

## 构造函数

### new

```dart
const StackFrame({
  required int number,
  required int column,
  required int line,
  required String packageScheme,
  required String package,
  required String packagePath,
  String className = '',
  required String method,
  bool isConstructor = false,
  required String source,
})
```

创建一个新的 StackFrame 实例。

如果不存在类（例如对于顶层库方法），[className] 可以是空字符串。

## 静态属性

### asynchronousSuspension

表示异步挂起的一个堆栈帧。

### stackOverFlowElision

表示 Dart 省略的堆栈溢出帧的一个堆栈帧。

## 静态方法

### fromStackString

```dart
List<StackFrame> fromStackString(String stack)
```

从 [StackTrace.toString] 方法的输出中解析出一组 [StackFrame]。

### fromStackTrace

```dart
List<StackFrame> fromStackTrace(StackTrace stack)
```

从一个 [StackTrace] 对象中解析出一组 [StackFrame]。

通常与 [StackTrace.current] 搭配使用较为有用。

### fromStackTraceLine

```dart
StackFrame? fromStackTraceLine(String line)
```

从 [StackTrace] 的单独一行中解析出单个 [StackFrame]。

如果格式不符合预期，则返回 `null`。

## 实例属性

### className

此帧的类名（如果有）。

对于库中的顶层方法或匿名闭包方法，此值可能为 `null`。

### column

源代码的列号。

### isConstructor

此帧是否从构造函数中抛出。

### line

源代码的行号。

### method

此帧的方法名。

如果该堆栈帧来自默认构造函数，此值将为空字符串。

### number

从零开始的帧编号。

此值可能为 -1，表示帧编号未知。

### package

此帧所属的包，例如 dart:core/errors_patch.dart 对应 "core"，或 package:flutter/src/widgets/text.dart 对应 "flutter"。

### packagePath

此帧对应文件的路径，例如 dart:core/errors_patch.dart 对应 "errors_patch.dart"，或 package:flutter/src/widgets/text.dart 对应 "src/widgets/text.dart"。

### packageScheme

此帧所属包的方案（scheme），例如 dart:core/errors_patch.dart 对应 "dart"，或 package:flutter/src/widgets/text.dart 对应 "package"。

path 属性指向源文件。

### source

此堆栈帧的原始来源。
