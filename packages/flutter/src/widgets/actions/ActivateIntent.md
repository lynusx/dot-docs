---
title: ActivateIntent
slug: ActivateIntent-class
---

An [Intent] that activates the currently focused control.

This intent is bound by default to the [LogicalKeyboardKey.space] key on all platforms, and also to the [LogicalKeyboardKey.enter] key on all platforms except the web, where ENTER doesn't toggle selection. On the web, ENTER is bound to [ButtonActivateIntent] instead.

See also:

- [WidgetsApp.defaultShortcuts], which contains the default shortcuts used in apps.
- [WidgetsApp.shortcuts], which defines the shortcuts to use in an application (and defaults to [WidgetsApp.defaultShortcuts]).

## 构造函数

### new

```dart
const ActivateIntent()
```

Creates an intent that activates the currently focused control.

