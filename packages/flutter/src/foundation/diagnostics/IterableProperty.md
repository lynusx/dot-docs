---
title: IterableProperty
slug: IterableProperty-class
---

Property with an `Iterable<T>` [value] that can be displayed with different [DiagnosticsTreeStyle] for custom rendering.

If [style] is [DiagnosticsTreeStyle.singleLine], the iterable is described as a comma separated list, otherwise the iterable is described as a line break separated list.

## 构造函数

### new

```dart
IterableProperty(
  String? name,
  T? value, {
  Object? defaultValue,
  String? ifNull,
  String? ifEmpty = '[]',
  DiagnosticsTreeStyle? style,
  bool showName,
  bool showSeparator,
  DiagnosticLevel level,
})
```

Create a diagnostics property for iterables (e.g. lists).

The [ifEmpty] argument is used to indicate how an iterable [value] with 0 elements is displayed. If [ifEmpty] equals null that indicates that an empty iterable [value] is not interesting to display similar to how [defaultValue] is used to indicate that a specific concrete value is not interesting to display.

## 实例属性

### level
override
no setter
Priority level of the diagnostic used to control which diagnostics should be shown and filtered.

If [ifEmpty] is null and the [value] is an empty [Iterable] then level [DiagnosticLevel.fine] is returned in a similar way to how an [ObjectFlagProperty] handles when [ifNull] is null and the [value] is null.

