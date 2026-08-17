---
title: AttributedStringProperty
slug: AttributedStringProperty-class
---

面向 [AttributedString] 的 [DiagnosticsProperty]，在没有属性时显示字符串本身，否则显示更多细节。

## 构造函数

### new

```dart
AttributedStringProperty(
  String? name,
  T? value, {
  bool showName,
  bool showWhenEmpty = false,
  Object? defaultValue,
  DiagnosticLevel level,
  String? description,
})
```

为 [AttributedString] 对象创建一个诊断属性。

此类属性用于 [SemanticsData] 对象。

## 实例属性

### showWhenEmpty

当 [value] 是一个 [AttributedString.string] 为空字符串的 [AttributedString] 时，是否显示该属性。

此设置会覆盖 [defaultValue]。
