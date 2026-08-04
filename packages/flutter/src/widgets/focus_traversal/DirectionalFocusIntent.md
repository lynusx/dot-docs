---
title: DirectionalFocusIntent
slug: DirectionalFocusIntent-class
---

An [Intent] that represents moving to the next focusable node in the given [direction].

This is the [Intent] bound by default to the [LogicalKeyboardKey.arrowUp], [LogicalKeyboardKey.arrowDown], [LogicalKeyboardKey.arrowLeft], and [LogicalKeyboardKey.arrowRight] keys in the [WidgetsApp], with the appropriate associated directions.

See [FocusTraversalPolicy] for more information about focus traversal.

## 构造函数

### new

```dart
const DirectionalFocusIntent(
  TraversalDirection direction, {
  bool ignoreTextFields = true,
})
```

Creates an intent used to move the focus in the given [direction].

## 实例属性

### direction
The direction in which to look for the next focusable node when the associated [DirectionalFocusAction] is invoked.

### ignoreTextFields
If true, then directional focus actions that occur within a text field will not happen when the focus node which received the key is a text field.

Defaults to true.

