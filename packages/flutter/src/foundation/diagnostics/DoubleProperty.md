---
title: DoubleProperty
slug: DoubleProperty-class
---

Property describing a [double] [value] with an optional [unit] of measurement.

Numeric formatting is optimized for debug message readability.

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

If specified, [unit] describes the unit for the [value] (e.g. px).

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

Property with a [value] that is computed only when needed.

Use if computing the property [value] may throw an exception or is expensive.

