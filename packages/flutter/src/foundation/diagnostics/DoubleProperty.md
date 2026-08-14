---
title: DoubleProperty
slug: DoubleProperty-class
---

用于描述 [double] 类型 [value]（可带可选度量 [unit]）的属性。

数值格式经过优化，以提升调试信息的可读性。

## 构造函数

### new

```dart
DoubleProperty(
  String? name,
  T? value, {
  String? ifNull,
  String? unit,
  String? tooltip,
  Object? defaultValue,
  bool showName,
  DiagnosticsTreeStyle? style,
  DiagnosticLevel level,
})
```

如果指定，[unit] 描述 [value] 的单位（例如 px）。

### lazy

```dart
DoubleProperty.lazy(
  String? name,
  ComputePropertyValueCallback<T> computeValue, {
  String? ifNull,
  bool showName,
  String? unit,
  String? tooltip,
  Object? defaultValue,
  DiagnosticLevel level,
})
```

此属性的 [value] 仅在需要时才会计算。

如果计算属性 [value] 可能抛出异常或开销较大，可使用此构造函数。
