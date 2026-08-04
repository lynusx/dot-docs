---
title: DiagnosticsStackTrace
slug: DiagnosticsStackTrace-class
---

Diagnostic with a [StackTrace] [value] suitable for displaying stack traces as part of a [FlutterError] object.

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

Creates a diagnostic for a stack trace.

[name] describes a name the stack trace is given, e.g. `When the exception was thrown, this was the stack`. [stackFilter] provides an optional filter to use to filter which frames are included. If no filter is specified, [FlutterError.defaultStackFilter] is used. [showSeparator] indicates whether to include a ':' after the [name].

### singleFrame

```dart
DiagnosticsStackTrace.singleFrame(
  String name, {
  required String frame,
  bool showSeparator,
})
```

Creates a diagnostic describing a single frame from a StackTrace.

