---
title: ScrollableState
slug: ScrollableState-class
---

State object for a [Scrollable] widget.

To manipulate a [Scrollable] widget's scroll position, use the object obtained from the [position] property.

To be informed of when a [Scrollable] widget is scrolling, use a [NotificationListener] to listen for [ScrollNotification] notifications.

This class is not intended to be subclassed. To specialize the behavior of a [Scrollable], provide it with a [ScrollPhysics].

## 实例属性

### deltaToScrollOrigin
no setter
An [Offset] that represents the absolute distance from the origin, or 0, of the [ScrollPosition] expressed in the associated [Axis].

Used by [EdgeDraggingAutoScroller] to progress the position forward when a drag gesture reaches the edge of the [Viewport].

### position
no setter
The manager for this [Scrollable] widget's viewport position.

To control what kind of [ScrollPosition] is created for a [Scrollable], provide it with custom [ScrollController] that creates the appropriate [ScrollPosition] in its [ScrollController.createScrollPosition] method.

### resolvedPhysics
no setter
The resolved [ScrollPhysics] of the [ScrollableState].

