---
title: CupertinoLinearActivityIndicator
slug: CupertinoLinearActivityIndicator-class
---

An iOS-style linear activity indicator.

The [CupertinoLinearActivityIndicator] is a linear progress bar that displays a colored bar to indicate the progress of an ongoing task.

<callout-box>

This example shows how [CupertinoLinearActivityIndicator] can be customized.

{@macro cupertino_ui.dartpad_guide}

{@example /example/lib/activity_indicator/cupertino_linear_activity_indicator.0.dart#body}

</callout-box>

See also:

- [CupertinoActivityIndicator], which is an iOS-style activity indicator that spins clockwise.
- <https://developer.apple.com/design/human-interface-guidelines/progress-indicators/>

## 构造函数

### new

```dart
const CupertinoLinearActivityIndicator({
  super.key,
  required double progress,
  double height = 4.5,
  Color? color,
})
```

Creates a linear iOS-style activity indicator.

## 实例属性

### color

The color of the progress bar.

This color represents the portion of the bar that indicates progress.

Defaults to [CupertinoColors.activeBlue] if no color is specified.

### height

The height of the line used to draw the linear activity indicator.

Defaults to 4.5 units. Must be positive.

### progress

The current progress of the linear activity indicator.

This value must be between 0.0 and 1.0. A value of 0.0 means no progress and 1.0 means that progress is complete.
