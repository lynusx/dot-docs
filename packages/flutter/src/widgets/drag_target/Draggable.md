---
title: Draggable
slug: Draggable-class
---

A widget that can be dragged from to a [DragTarget].

When a draggable widget recognizes the start of a drag gesture, it displays a [feedback] widget that tracks the user's finger across the screen. If the user lifts their finger while on top of a [DragTarget], that target is given the opportunity to accept the [data] carried by the draggable.

The [ignoringFeedbackPointer] defaults to true, which means that the [feedback] widget ignores the pointer during hit testing. Similarly, [ignoringFeedbackSemantics] defaults to true, and the [feedback] also ignores semantics when building the semantics tree.

On multitouch devices, multiple drags can occur simultaneously because there can be multiple pointers in contact with the device at once. To limit the number of simultaneous drags, use the [maxSimultaneousDrags] property. The default is to allow an unlimited number of simultaneous drags.

This widget displays [child] when zero drags are under way. If [childWhenDragging] is non-null, this widget instead displays [childWhenDragging] when one or more drags are underway. Otherwise, this widget always displays [child].

{@youtube 560 315 https://www.youtube.com/watch?v=q4x2G_9-Mu0}

{@tool dartpad}
The following example has a [Draggable] widget along with a [DragTarget] in a row demonstrating an incremented `acceptedData` integer value when you drag the element to the target.

** See code in examples/api/lib/widgets/drag_target/draggable.0.dart **
{@end-tool}

See also:

- [DragTarget]
- [LongPressDraggable]

## 构造函数

### new

```dart
const Draggable({
  Key? key,
  required Widget child,
  required Widget feedback,
  T? data,
  Axis? axis,
  Widget? childWhenDragging,
  Offset feedbackOffset = Offset.zero,
  DragAnchorStrategy dragAnchorStrategy = childDragAnchorStrategy,
  Axis? affinity,
  int? maxSimultaneousDrags,
  VoidCallback? onDragStarted,
  DragUpdateCallback? onDragUpdate,
  DraggableCanceledCallback? onDraggableCanceled,
  DragEndCallback? onDragEnd,
  VoidCallback? onDragCompleted,
  bool ignoringFeedbackSemantics = true,
  bool ignoringFeedbackPointer = true,
  bool rootOverlay = false,
  HitTestBehavior hitTestBehavior = HitTestBehavior.deferToChild,
  AllowedButtonsFilter? allowedButtonsFilter,
})
```

Creates a widget that can be dragged to a [DragTarget].

If [maxSimultaneousDrags] is non-null, it must be non-negative.

## 实例属性

### affinity
Controls how this widget competes with other gestures to initiate a drag.

If affinity is null, this widget initiates a drag as soon as it recognizes a tap down gesture, regardless of any directionality. If affinity is horizontal (or vertical), then this widget will compete with other horizontal (or vertical, respectively) gestures.

For example, if this widget is placed in a vertically scrolling region and has horizontal affinity, pointer motion in the vertical direction will result in a scroll and pointer motion in the horizontal direction will result in a drag. Conversely, if the widget has a null or vertical affinity, pointer motion in any direction will result in a drag rather than in a scroll because the draggable widget, being the more specific widget, will out-compete the [Scrollable] for vertical gestures.

For the directions this widget can be dragged in after the drag event starts, see [Draggable.axis].

### allowedButtonsFilter
{@macro flutter.gestures.multidrag._allowedButtonsFilter}

### axis
The [Axis] to restrict this draggable's movement, if specified.

When axis is set to [Axis.horizontal], this widget can only be dragged horizontally. Behavior is similar for [Axis.vertical].

Defaults to allowing drag on both [Axis.horizontal] and [Axis.vertical].

When null, allows drag on both [Axis.horizontal] and [Axis.vertical].

For the direction of gestures this widget competes with to start a drag event, see [Draggable.affinity].

### child
The widget below this widget in the tree.

This widget displays [child] when zero drags are under way. If [childWhenDragging] is non-null, this widget instead displays [childWhenDragging] when one or more drags are underway. Otherwise, this widget always displays [child].

The [feedback] widget is shown under the pointer when a drag is under way.

To limit the number of simultaneous drags on multitouch devices, see [maxSimultaneousDrags].

{@macro flutter.widgets.ProxyWidget.child}

### childWhenDragging
The widget to display instead of [child] when one or more drags are under way.

If this is null, then this widget will always display [child] (and so the drag source representation will not change while a drag is under way).

The [feedback] widget is shown under the pointer when a drag is under way.

To limit the number of simultaneous drags on multitouch devices, see [maxSimultaneousDrags].

### data
The data that will be dropped by this draggable.

### dragAnchorStrategy
A strategy that is used by this draggable to get the anchor offset when it is dragged.

The anchor offset refers to the distance between the users' fingers and the [feedback] widget when this draggable is dragged.

This property's value is a function that implements [DragAnchorStrategy]. There are two built-in functions that can be used:

- [childDragAnchorStrategy], which displays the feedback anchored at the position of the original child.

- [pointerDragAnchorStrategy], which displays the feedback anchored at the position of the touch that started the drag.

Defaults to [childDragAnchorStrategy].

### feedback
The widget to show under the pointer when a drag is under way.

See [child] and [childWhenDragging] for information about what is shown at the location of the [Draggable] itself when a drag is under way.

### feedbackOffset
The feedbackOffset can be used to set the hit test target point for the purposes of finding a drag target. It is especially useful if the feedback is transformed compared to the child.

### hitTestBehavior
How to behave during hit test.

Defaults to [HitTestBehavior.deferToChild].

### ignoringFeedbackPointer
Whether the [feedback] widget is ignored during hit testing.

Regardless of whether this widget is ignored during hit testing, it will still consume space during layout and be visible during painting.

Defaults to true.

### ignoringFeedbackSemantics
Whether the semantics of the [feedback] widget is ignored when building the semantics tree.

This value should be set to false when the [feedback] widget is intended to be the same object as the [child]. Placing a [GlobalKey] on this widget will ensure semantic focus is kept on the element as it moves in and out of the feedback position.

Defaults to true.

### maxSimultaneousDrags
How many simultaneous drags to support.

When null, no limit is applied. Set this to 1 if you want to only allow the drag source to have one item dragged at a time. Set this to 0 if you want to prevent the draggable from actually being dragged.

If you set this property to 1, consider supplying an "empty" widget for [childWhenDragging] to create the illusion of actually moving [child].

### onDragCompleted
Called when the draggable is dropped and accepted by a [DragTarget].

This function might be called after this widget has been removed from the tree. For example, if a drag was in progress when this widget was removed from the tree and the drag ended up completing, this callback will still be called. For this reason, implementations of this callback might need to check [State.mounted] to check whether the state receiving the callback is still in the tree.

### onDragEnd
Called when the draggable is dropped.

The velocity and offset at which the pointer was moving when it was dropped is available in the [DraggableDetails]. Also included in the `details` is whether the draggable's [DragTarget] accepted it.

This function will only be called while this widget is still mounted to the tree (i.e. [State.mounted] is true).

### onDragStarted
Called when the draggable starts being dragged.

### onDragUpdate
Called when the draggable is dragged.

This function will only be called while this widget is still mounted to the tree (i.e. [State.mounted] is true), and if this widget has actually moved.

### onDraggableCanceled
Called when the draggable is dropped without being accepted by a [DragTarget].

This function might be called after this widget has been removed from the tree. For example, if a drag was in progress when this widget was removed from the tree and the drag ended up being canceled, this callback will still be called. For this reason, implementations of this callback might need to check [State.mounted] to check whether the state receiving the callback is still in the tree.

### rootOverlay
Whether the feedback widget will be put on the root [Overlay].

When false, the feedback widget will be put on the closest [Overlay]. When true, the [feedback] widget will be put on the farthest (aka root) [Overlay].

Defaults to false.

## 实例方法

### createRecognizer

```dart
MultiDragGestureRecognizer createRecognizer(
  GestureMultiDragStartCallback onStart,
)
```

Creates a gesture recognizer that recognizes the start of the drag.

Subclasses can override this function to customize when they start recognizing a drag.

