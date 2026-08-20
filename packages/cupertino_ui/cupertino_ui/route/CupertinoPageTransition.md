---
title: CupertinoPageTransition
slug: CupertinoPageTransition-class
---

Provides an iOS-style page transition animation.

The page slides in from the right and exits in reverse. It also shifts to the left in a parallax motion when another page enters to cover it.

## 构造函数

### new

```dart
const CupertinoPageTransition({
  super.key,
  required Animation<double> primaryRouteAnimation,
  required Animation<double> secondaryRouteAnimation,
  required Widget child,
  required bool linearTransition,
})
```

Creates an iOS-style page transition.

## 静态方法

### delegatedTransition

```dart
Widget? delegatedTransition(
  BuildContext context,
  Animation<double> animation,
  Animation<double> secondaryAnimation,
  bool allowSnapshotting,
  Widget? child,
)
```

The Cupertino styled [DelegatedTransitionBuilder] provided to the previous route.

{@macro flutter.widgets.delegatedTransition}

## 实例属性

### child

The widget below this widget in the tree.

### linearTransition

- `linearTransition` is whether to perform the transitions linearly. Used to precisely track back gesture drags.

### primaryRouteAnimation

- `primaryRouteAnimation` is a linear route animation from 0.0 to 1.0 when this screen is being pushed.

### secondaryRouteAnimation

- `secondaryRouteAnimation` is a linear route animation from 0.0 to 1.0 when another screen is being pushed on top of this one.
