---
title: ShortcutMapProperty
slug: ShortcutMapProperty-class
---

A [DiagnosticsProperty] which handles formatting a `Map<LogicalKeySet, Intent>` (the same type as the [Shortcuts.shortcuts] property) so that its diagnostic output is human-readable.

## 构造函数

### new

```dart
ShortcutMapProperty(
  String? name,
  T? value, {
  bool showName,
  Object? defaultValue,
  DiagnosticLevel level,
  String? description,
})
```

Create a diagnostics property for `Map<ShortcutActivator, Intent>` objects, which are the same type as the [Shortcuts.shortcuts] property.

