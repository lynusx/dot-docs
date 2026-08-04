---
title: DiagnosticsBlock
slug: DiagnosticsBlock-class
---

[DiagnosticsNode] that exists mainly to provide a container for other diagnostics that typically lacks a meaningful value of its own.

This class is typically used for displaying complex nested error messages.

## 构造函数

### new

```dart
DiagnosticsBlock({
  String? name,
  DiagnosticsTreeStyle? style = DiagnosticsTreeStyle.whitespace,
  bool showName = true,
  bool showSeparator,
  String? linePrefix,
  Object? value,
  String? description,
  DiagnosticLevel level = DiagnosticLevel.info,
  bool allowTruncate = false,
  List<DiagnosticsNode> children = const <DiagnosticsNode>[],
  List<DiagnosticsNode> properties = const <DiagnosticsNode>[],
})
```

Creates a diagnostic with properties specified by [properties] and children specified by [children].

