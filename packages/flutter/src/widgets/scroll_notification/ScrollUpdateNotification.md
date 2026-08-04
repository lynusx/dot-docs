---
title: ScrollUpdateNotification
slug: ScrollUpdateNotification-class
---

A notification that a [Scrollable] widget has changed its scroll position.

See also:

- [OverscrollNotification], which indicates that a [Scrollable] widget has not changed its scroll position because the change would have caused its scroll position to go outside its scroll bounds.
- [ScrollNotification], which describes the notification lifecycle.

## 构造函数

### new

```dart
ScrollUpdateNotification({
  required ScrollMetrics metrics,
  required BuildContext? context,
  DragUpdateDetails? dragDetails,
  double? scrollDelta,
  int? depth,
})
```

Creates a notification that a [Scrollable] widget has changed its scroll position.

## 实例属性

### dragDetails
If the [Scrollable] changed its scroll position because of a drag, the details about that drag update.

Otherwise, null.

### scrollDelta
The distance by which the [Scrollable] was scrolled, in logical pixels.

