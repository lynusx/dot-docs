---
title: OverscrollNotification
slug: OverscrollNotification-class
---

A notification that a [Scrollable] widget has not changed its scroll position because the change would have caused its scroll position to go outside of its scroll bounds.

See also:

- [ScrollUpdateNotification], which indicates that a [Scrollable] widget has changed its scroll position.
- [ScrollNotification], which describes the notification lifecycle.

## 构造函数

### new

```dart
OverscrollNotification({
  required ScrollMetrics metrics,
  required BuildContext? context,
  DragUpdateDetails? dragDetails,
  required double overscroll,
  double velocity = 0.0,
})
```

Creates a notification that a [Scrollable] widget has changed its scroll position outside of its scroll bounds.

## 实例属性

### dragDetails
If the [Scrollable] overscrolled because of a drag, the details about that drag update.

Otherwise, null.

### overscroll
The number of logical pixels that the [Scrollable] avoided scrolling.

This will be negative for overscroll on the "start" side and positive for overscroll on the "end" side.

### velocity
The velocity at which the [ScrollPosition] was changing when this overscroll happened.

This will typically be 0.0 for touch-driven overscrolls, and positive for overscrolls that happened from a [BallisticScrollActivity] or [DrivenScrollActivity].

