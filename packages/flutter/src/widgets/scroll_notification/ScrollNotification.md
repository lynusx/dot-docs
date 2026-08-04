---
title: ScrollNotification
slug: ScrollNotification-class
---

A [Notification] related to scrolling.

[Scrollable] widgets notify their ancestors about scrolling-related changes. The notifications have the following lifecycle:

- A [ScrollStartNotification], which indicates that the widget has started scrolling.
- Zero or more [ScrollUpdateNotification]s, which indicate that the widget has changed its scroll position, mixed with zero or more [OverscrollNotification]s, which indicate that the widget has not changed its scroll position because the change would have caused its scroll position to go outside its scroll bounds.
- Interspersed with the [ScrollUpdateNotification]s and [OverscrollNotification]s are zero or more [UserScrollNotification]s, which indicate that the user has changed the direction in which they are scrolling.
- A [ScrollEndNotification], which indicates that the widget has stopped scrolling.
- A [UserScrollNotification], with a [UserScrollNotification.direction] of [ScrollDirection.idle].

Notifications bubble up through the tree, which means a given [NotificationListener] will receive notifications for all descendant [Scrollable] widgets. To focus on notifications from the nearest [Scrollable] descendant, check that the [depth] property of the notification is zero.

When a scroll notification is received by a [NotificationListener], the listener will have already completed build and layout, and it is therefore too late for that widget to call [State.setState]. Any attempt to adjust the build or layout based on a scroll notification would result in a layout that lagged one frame behind, which is a poor user experience. Scroll notifications are therefore primarily useful for paint effects (since paint happens after layout). The [GlowingOverscrollIndicator] and [Scrollbar] widgets are examples of paint effects that use scroll notifications.

{@tool dartpad}
This sample shows the difference between using a [ScrollController] or a [NotificationListener] of type [ScrollNotification] to listen to scrolling activities. Toggling the [Radio] button switches between the two. Using a [ScrollNotification] will provide details about the scrolling activity, along with the metrics of the [ScrollPosition], but not the scroll position object itself. By listening with a [ScrollController], the position object is directly accessible. Both of these types of notifications are only triggered by scrolling.

** See code in examples/api/lib/widgets/scroll_position/scroll_controller_notification.0.dart **
{@end-tool}

To drive layout based on the scroll position, consider listening to the [ScrollPosition] directly (or indirectly via a [ScrollController]). This will not notify when the [ScrollMetrics] of a given scroll position changes, such as when the window is resized, changing the dimensions of the [Viewport]. In order to listen to changes in scroll metrics, use a [NotificationListener] of type [ScrollMetricsNotification]. This type of notification differs from [ScrollNotification], as it is not associated with the activity of scrolling, but rather the dimensions of the scrollable area.

{@tool dartpad}
This sample shows how a [ScrollMetricsNotification] is dispatched when the `windowSize` is changed. Press the floating action button to increase the scrollable window's size.

** See code in examples/api/lib/widgets/scroll_position/scroll_metrics_notification.0.dart **
{@end-tool}

## 构造函数

### new

```dart
ScrollNotification({
  required ScrollMetrics metrics,
  required BuildContext? context,
})
```

Initializes fields for subclasses.

## 实例属性

### context
The build context of the widget that fired this notification.

This can be used to find the scrollable's render objects to determine the size of the viewport, for instance.

### metrics
A description of a [Scrollable]'s contents, useful for modeling the state of its viewport.

