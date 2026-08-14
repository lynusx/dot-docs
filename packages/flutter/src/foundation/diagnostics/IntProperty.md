---
title: IntProperty
slug: IntProperty-class
---

值为 int 类型的属性，可带一个可选的度量单位。

单位示例包括 "px" 和 "ms"。

## 构造函数

### new

```dart
IntProperty(
  String? name,
  T? value, {
  String? ifNull,
  bool showName,
  String? unit,
  Object? defaultValue,
  DiagnosticsTreeStyle? style,
  DiagnosticLevel level,
})
```

创建一个用于整数的诊断属性。
