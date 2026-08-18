---
title: CupertinoActivityIndicator
slug: CupertinoActivityIndicator-class
---

An iOS-style activity indicator that spins clockwise.

{@youtube 560 315 https://www.youtube.com/watch?v=AENVH-ZqKDQ}

{@tool dartpad}
This example shows how [CupertinoActivityIndicator] can be customized.

** See code in examples/api/lib/cupertino/activity_indicator/cupertino_activity_indicator.0.dart **
{@end-tool}

See also:

- [CupertinoLinearActivityIndicator], which displays progress along a line.
- <https://developer.apple.com/design/human-interface-guidelines/progress-indicators/>

## 构造函数

### new

```dart
const CupertinoActivityIndicator({
  Key? key,
  Color? color,
  bool animating = true,
  double radius = _kDefaultIndicatorRadius,
})
```

Creates an iOS-style activity indicator that spins clockwise.

### partiallyRevealed

```dart
const CupertinoActivityIndicator.partiallyRevealed({
  Key? key,
  Color? color,
  double radius = _kDefaultIndicatorRadius,
  double progress = 1.0,
})
```

Creates a non-animated iOS-style activity indicator that displays a partial count of ticks based on the value of [progress].

When provided, the value of [progress] must be between 0.0 (zero ticks will be shown) and 1.0 (all ticks will be shown) inclusive. Defaults to 1.0.

## 实例属性

### animating

Whether the activity indicator is running its animation.

Defaults to true.

### color

Color of the activity indicator.

Defaults to color extracted from native iOS.

### progress

Determines the percentage of spinner ticks that will be shown. Typical usage would display all ticks, however, this allows for more fine-grained control such as during pull-to-refresh when the drag-down action shows one tick at a time as the user continues to drag down.

Defaults to one. Must be between zero and one, inclusive.

### radius

Radius of the spinner widget.

Defaults to 10 pixels. Must be positive.
