---
title: DiagnosticableNode
slug: DiagnosticableNode-class
---

[DiagnosticsNode] that lazily calls the associated [Diagnosticable] [value] to implement [getChildren] and [getProperties].

## 构造函数

### new

```dart
DiagnosticableNode({
  String? name,
  required T value,
  required DiagnosticsTreeStyle? style,
})
```

Create a diagnostics describing a [Diagnosticable] value.

## 实例属性

### builder
no setter
Retrieve the [DiagnosticPropertiesBuilder] of current node.

It will cache the result to prevent duplicate operation.

