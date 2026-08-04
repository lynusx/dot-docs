---
title: AttributedStringProperty
slug: AttributedStringProperty-class
---

A [DiagnosticsProperty] for [AttributedString]s, which shows a string when there are no attributes, and more details otherwise.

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

Create a diagnostics property for an [AttributedString] object.

Such properties are used with [SemanticsData] objects.

## 实例属性

### showWhenEmpty
Whether to show the property when the [value] is an [AttributedString] whose [AttributedString.string] is the empty string.

This overrides [defaultValue].

