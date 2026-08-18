---
title: CupertinoSheetTransition
slug: CupertinoSheetTransition-class
---

Provides an iOS-style sheet transition.

The page slides up and stops below the top of the screen. When covered by another sheet view, it will slide slightly up and scale down to appear stacked behind the new sheet.

## 构造函数

### new

```dart
const CupertinoSheetTransition({
  Key? key,
  required Animation<double> primaryRouteAnimation,
  required Animation<double> secondaryRouteAnimation,
  required Widget child,
  required bool linearTransition,
  double topGap = _kTopGapRatio,
})
```

Creates an iOS style sheet transition.

## 静态方法

### delegateTransition

```dart
Widget delegateTransition(
  BuildContext context,
  Animation<double> animation,
  Animation<double> secondaryAnimation,
  bool allowSnapshotting,
  Widget? child,
)
```

The primary delegated transition. Will slide a non [CupertinoSheetRoute] page down.

Provided to the previous route to coordinate transitions between routes.

If a [CupertinoSheetRoute] already exists in the stack, then it will slide the previous sheet upwards instead.

## 实例属性

### child

The widget below this widget in the tree.

### linearTransition

Whether to perform the transition linearly.

Used to respond to a drag gesture.

### primaryRouteAnimation

`primaryRouteAnimation` is a linear route animation from 0.0 to 1.0 when this screen is being pushed.

### secondaryRouteAnimation

`secondaryRouteAnimation` is a linear route animation from 0.0 to 1.0 when another screen is being pushed on top of this one.

### topGap

The gap between the top of the screen and the top of the sheet as a ratio of the screen height.

{@template flutter.cupertino.CupertinoSheetTransition.topGap}
This value should be between 0.0 and 0.9, where 0.0 means no gap (sheet extends to the top of the screen) and 0.9 means the sheet covers only the bottom 10% of the screen. A value of 0.08 represents 8% of the screen height.

If not provided, defaults to a value of 0.08.
{@endtemplate}
