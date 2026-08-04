---
title: FlagsSummary
slug: FlagsSummary-class
---

A summary of multiple properties, indicating whether each of them is present (non-null) or absent (null).

Each entry of [value] is described by its key. The eventual description will be a list of keys of non-null entries.

The [ifEmpty] describes the entire collection of [value] when it contains no non-null entries. If [ifEmpty] is omitted, [level] will be [DiagnosticLevel.hidden] when [value] contains no non-null entries.

This kind of diagnostics property is typically used for opaque values, like closures, where presenting the actual object is of dubious value but where reporting the presence or absence of the value is much more useful.

See also:

- [ObjectFlagProperty], which provides similar functionality but accepts only one flag, and is preferred if there is only one entry.
- [IterableProperty], which provides similar functionality describing the values a collection of objects.

## 构造函数

### new

```dart
FlagsSummary(
  String? name,
  T? value, {
  String? ifEmpty,
  bool showName,
  bool showSeparator,
  DiagnosticLevel level,
})
```

Create a summary for multiple properties, indicating whether each of them is present (non-null) or absent (null).

The [value], [showName], [showSeparator] and [level] arguments must not be null.

## 实例属性

### level
override
no setter
Priority level of the diagnostic used to control which diagnostics should be shown and filtered.

If [ifEmpty] is null and the [value] contains no non-null entries, then level [DiagnosticLevel.hidden] is returned.

