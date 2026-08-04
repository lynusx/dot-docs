---
title: TwoDimensionalScrollableState
slug: TwoDimensionalScrollableState-class
---

State object for a [TwoDimensionalScrollable] widget.

To manipulate one of the internal [Scrollable] widget's scroll position, use the object obtained from the [verticalScrollable] or [horizontalScrollable] property.

To be informed of when a [TwoDimensionalScrollable] widget is scrolling, use a [NotificationListener] to listen for [ScrollNotification]s. Both axes will have the same viewport depth since there is only one viewport, and so should be differentiated by the [Axis] of the [ScrollMetrics] provided by the notification.

## 实例属性

### horizontalScrollable
no setter
The [ScrollableState] of the horizontal axis.

Accessible by calling [TwoDimensionalScrollable.of].

Alternatively, [Scrollable.of] can be used by providing [Axis.horizontal] to the `axis` parameter.

### verticalScrollable
no setter
The [ScrollableState] of the vertical axis.

Accessible by calling [TwoDimensionalScrollable.of].

Alternatively, [Scrollable.of] can be used by providing [Axis.vertical] to the `axis` parameter.

