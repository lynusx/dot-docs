---
title: ScrollEndNotification
slug: ScrollEndNotification-class
---

A notification that a [Scrollable] widget has stopped scrolling.

{@tool dartpad}
This sample shows how you can trigger an auto-scroll, which aligns the last partially visible fixed-height list item, by listening for this notification with a [NotificationListener]. This sort of thing can also be done by listening to the [ScrollController]'s [ScrollPosition.isScrollingNotifier]. An alternative example is provided with [ScrollPosition.isScrollingNotifier].

** See code in examples/api/lib/widgets/scroll_end_notification/scroll_end_notification.0.dart **
{@end-tool}


{@tool dartpad}
This example auto-scrolls one special "aligned item" sliver to the top or bottom of the viewport, whenever it's partially visible (because it overlaps the top or bottom of the viewport). This example differs from the previous one in that the layout of an individual sliver is retrieved from its [RenderSliver] via a [GlobalKey]. The example does not rely on all of the list items having the same extent.

** See code in examples/api/lib/widgets/scroll_end_notification/scroll_end_notification.1.dart **
{@end-tool}
See also:

- [ScrollStartNotification], which indicates that scrolling has started.
- [ScrollNotification], which describes the notification lifecycle.

## 构造函数

### new

```dart
ScrollEndNotification({
  required ScrollMetrics metrics,
  required BuildContext? context,
  DragEndDetails? dragDetails,
})
```

Creates a notification that a [Scrollable] widget has stopped scrolling.

## 实例属性

### dragDetails
If the [Scrollable] stopped scrolling because of a drag, the details about that drag end.

Otherwise, null.

If a drag ends with some residual velocity, a typical [ScrollPhysics] will start a ballistic scroll, which delays the [ScrollEndNotification] until the ballistic simulation completes, at which time [dragDetails] will be null. If the residual velocity is too small to trigger ballistic scrolling, then the [ScrollEndNotification] will be dispatched immediately and [dragDetails] will be non-null.

