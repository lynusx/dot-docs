---
title: DiagnosticsBlock
slug: DiagnosticsBlock-class
---

[DiagnosticsNode] 的一种，主要用作其他诊断信息的容器，自身通常没有实际意义上的值。

此类通常用于显示复杂的嵌套错误消息。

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

创建一个诊断信息，其属性由 [properties] 指定，子项由 [children] 指定。
