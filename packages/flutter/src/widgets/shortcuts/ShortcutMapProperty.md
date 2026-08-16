---
title: ShortcutMapProperty
slug: ShortcutMapProperty-class
---

一个 [DiagnosticsProperty]，用于格式化 `Map<LogicalKeySet, Intent>`（与 [Shortcuts.shortcuts] 属性类型相同），使其诊断输出便于人类阅读。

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

为 `Map<ShortcutActivator, Intent>` 对象创建一个诊断属性，该类型与 [Shortcuts.shortcuts] 属性相同。
