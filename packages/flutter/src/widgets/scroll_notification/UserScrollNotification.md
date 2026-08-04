---
title: UserScrollNotification
slug: UserScrollNotification-class
---

A notification that the user has changed the [ScrollDirection] in which they are scrolling, or have stopped scrolling.

For the direction that the [ScrollView] is oriented to, and the direction contents are being laid out in, see [AxisDirection] & [GrowthDirection].

{@macro flutter.rendering.ScrollDirection.sample}

See also:

- [ScrollNotification], which describes the notification lifecycle.

## 构造函数

### new

```dart
UserScrollNotification({
  required ScrollMetrics metrics,
  required BuildContext? context,
  required ScrollDirection direction,
})
```

Creates a notification that the user has changed the direction in which they are scrolling.

## 实例属性

### direction
The direction in which the user is scrolling.

This does not represent the current [AxisDirection] or [GrowthDirection] of the [Viewport], which respectively represent the direction that the scroll offset is increasing in, and the direction that contents are being laid out in.

{@macro flutter.rendering.ScrollDirection.sample}

