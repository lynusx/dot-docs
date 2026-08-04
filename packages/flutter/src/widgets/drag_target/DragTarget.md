---
title: DragTarget
slug: DragTarget-class
---

A widget that receives data when a [Draggable] widget is dropped.

When a draggable is dragged on top of a drag target, the drag target is asked whether it will accept the data the draggable is carrying. If the user does drop the draggable on top of the drag target (and the drag target has indicated that it will accept the draggable's data), then the drag target is asked to accept the draggable's data.

See also:

- [Draggable]
- [LongPressDraggable]

## 构造函数

### new

```dart
const DragTarget({
  Key? key,
  required DragTargetBuilder<T> builder,
  DragTargetWillAccept<T>? onWillAccept,
  DragTargetWillAcceptWithDetails<T>? onWillAcceptWithDetails,
  DragTargetAccept<T>? onAccept,
  DragTargetAcceptWithDetails<T>? onAcceptWithDetails,
  DragTargetLeave<T>? onLeave,
  DragTargetMove<T>? onMove,
  HitTestBehavior hitTestBehavior = HitTestBehavior.translucent,
})
```

Creates a widget that receives drags.

## 实例属性

### builder
Called to build the contents of this widget.

The builder can build different widgets depending on what is being dragged into this drag target.

[onWillAccept] or [onWillAcceptWithDetails] is called when a draggable enters the target. If true, then the data will appear in `candidateData`, else in `rejectedData`.

Typically the builder will check `candidateData` and `rejectedData` and build a widget that indicates the result of dropping the `candidateData` onto this target.

The `candidateData` and `rejectedData` are [List] types to support multiple simultaneous drags.

If unexpected `null` values in `candidateData` or `rejectedData`, ensure that the `data` argument of the [Draggable] is not `null`.

### hitTestBehavior
How to behave during hit testing.

Defaults to [HitTestBehavior.translucent].

### onAccept
Called when an acceptable piece of data was dropped over this drag target. It will not be called if `data` is `null`.

Equivalent to [onAcceptWithDetails], but only includes the data.

### onAcceptWithDetails
Called when an acceptable piece of data was dropped over this drag target. It will not be called if `data` is `null`.

Equivalent to [onAccept], but with information, including the data, in a [DragTargetDetails].

### onLeave
Called when a given piece of data being dragged over this target leaves the target.

### onMove
Called when a [Draggable] moves within this [DragTarget]. It will not be called if `data` is `null`.

This includes entering and leaving the target.

### onWillAccept
Called to determine whether this widget is interested in receiving a given piece of data being dragged over this drag target.

Called when a piece of data enters the target. This will be followed by either [onAccept] and [onAcceptWithDetails], if the data is dropped, or [onLeave], if the drag leaves the target.

Equivalent to [onWillAcceptWithDetails], but only includes the data.

Must not be provided if [onWillAcceptWithDetails] is provided.

### onWillAcceptWithDetails
Called to determine whether this widget is interested in receiving a given piece of data being dragged over this drag target.

Called when a piece of data enters the target. This will be followed by either [onAccept] and [onAcceptWithDetails], if the data is dropped, or [onLeave], if the drag leaves the target.

Equivalent to [onWillAccept], but with information, including the data, in a [DragTargetDetails].

Must not be provided if [onWillAccept] is provided.

