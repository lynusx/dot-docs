---
title: CupertinoFullscreenDialogTransition
slug: CupertinoFullscreenDialogTransition-class
---

An iOS-style transition used for summoning fullscreen dialogs.

For example, used when creating a new calendar event by bringing in the next screen from the bottom.

## 构造函数

### new

```dart
const CupertinoFullscreenDialogTransition({
  super.key,
  required Animation<double> primaryRouteAnimation,
  required Animation<double> secondaryRouteAnimation,
  required Widget child,
  required bool linearTransition,
})
```

Creates an iOS-style transition used for summoning fullscreen dialogs.

## 实例属性

### child

The widget below this widget in the tree.

### linearTransition

- `linearTransition` is whether to perform the transitions linearly. Used to precisely track back gesture drags.

### primaryRouteAnimation

- `primaryRouteAnimation` is a linear route animation from 0.0 to 1.0 when this screen is being pushed.

### secondaryRouteAnimation

- `secondaryRouteAnimation` is a linear route animation from 0.0 to 1.0 when another screen is being pushed on top of this one.
