---
title: EnumProperty
slug: EnumProperty-class
---

[DiagnosticsProperty] that has an [Enum] as value.

The enum value is displayed with the enum name stripped. For example: [HitTestBehavior.deferToChild] is shown as `deferToChild`.

This class can be used with enums and returns the enum's name getter. It can also be used with nullable properties; the null value is represented as `null`.

See also:

- [DiagnosticsProperty] which documents named parameters common to all [DiagnosticsProperty].

## 构造函数

### new

```dart
EnumProperty(
  String? name,
  T? value, {
  Object? defaultValue,
  DiagnosticLevel level,
})
```

Create a diagnostics property that displays an enum.

The [level] argument must also not be null.

