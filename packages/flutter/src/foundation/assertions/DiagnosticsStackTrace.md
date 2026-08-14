---
title: DiagnosticsStackTrace
slug: DiagnosticsStackTrace-class
---

一种诊断信息，其 [value] 为 [StackTrace]，适合作为 [FlutterError] 对象的一部分来显示堆栈跟踪。

## 构造函数

### new

```dart
DiagnosticsStackTrace(
  String name,
  StackTrace? stack, {
  IterableFilter<String>? stackFilter,
  bool showSeparator,
})
```

创建一个用于堆栈跟踪的诊断信息。

[name] 描述赋予该堆栈跟踪的名称，例如 `When the exception was thrown, this was the stack`。[stackFilter] 提供一个可选的过滤器，用于筛选要包含的帧。如果未指定过滤器，则使用 [FlutterError.defaultStackFilter]。[showSeparator] 指示是否在 [name] 后面添加一个 ":"。

### singleFrame

```dart
DiagnosticsStackTrace.singleFrame(
  String name, {
  required String frame,
  bool showSeparator,
})
```

创建一个诊断信息，描述来自 StackTrace 的单个帧。
