---
title: ScrollStartNotification
slug: ScrollStartNotification-class
---

A notification that a [Scrollable] widget has started scrolling.

See also:

- [ScrollEndNotification], which indicates that scrolling has stopped.
- [ScrollNotification], which describes the notification lifecycle.

## 构造函数

### new

```dart
ScrollStartNotification({
  required ScrollMetrics metrics,
  required BuildContext? context,
  DragStartDetails? dragDetails,
})
```

Creates a notification that a [Scrollable] widget has started scrolling.

## 实例属性

### dragDetails
If the [Scrollable] started scrolling because of a drag, the details about that drag start.

Otherwise, null.

