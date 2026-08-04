---
title: ButtonActivateIntent
slug: ButtonActivateIntent-class
---

An [Intent] that activates the currently focused button.

This intent is bound by default to the [LogicalKeyboardKey.enter] key on the web, where ENTER can be used to activate buttons, but not toggle selection. All other platforms bind [LogicalKeyboardKey.enter] to [ActivateIntent].

See also:

- [WidgetsApp.defaultShortcuts], which contains the default shortcuts used in apps.
- [WidgetsApp.shortcuts], which defines the shortcuts to use in an application (and defaults to [WidgetsApp.defaultShortcuts]).

## 构造函数

### new

```dart
const ButtonActivateIntent()
```

Creates an intent that activates the currently focused control, if it's a button.

