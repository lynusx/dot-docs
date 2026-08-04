---
title: DirectionalFocusAction
slug: DirectionalFocusAction-class
---

An [Action] that moves the focus to the focusable node in the direction configured by the associated [DirectionalFocusIntent.direction].

This is the [Action] associated with [DirectionalFocusIntent] and bound by default to the [LogicalKeyboardKey.arrowUp], [LogicalKeyboardKey.arrowDown], [LogicalKeyboardKey.arrowLeft], and [LogicalKeyboardKey.arrowRight] keys in the [WidgetsApp], with the appropriate associated directions.

## 构造函数

### new

```dart
DirectionalFocusAction()
```

Creates a [DirectionalFocusAction].

### forTextField

```dart
DirectionalFocusAction.forTextField()
```

Creates a [DirectionalFocusAction] that ignores [DirectionalFocusIntent]s whose `ignoreTextFields` field is true.

