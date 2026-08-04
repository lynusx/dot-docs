---
title: StringProperty
slug: StringProperty-class
---

Property which encloses its string [value] in quotes.

See also:

- [MessageProperty], which is a better fit for showing a message instead of describing a property with a string value.

## 构造函数

### new

```dart
StringProperty(
  String? name,
  T? value, {
  String? description,
  String? tooltip,
  bool showName,
  Object? defaultValue,
  bool quoted = true,
  String? ifEmpty,
  DiagnosticsTreeStyle? style,
  DiagnosticLevel level,
})
```

Create a diagnostics property for strings.

## 实例属性

### quoted
Whether the value is enclosed in double quotes.

