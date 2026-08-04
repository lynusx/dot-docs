---
title: LongPressDraggable
slug: LongPressDraggable-class
---

Makes its child draggable starting from long press.

See also:

- [Draggable], similar to the [LongPressDraggable] widget but happens immediately.
- [DragTarget], a widget that receives data when a [Draggable] widget is dropped.

## 构造函数

### new

```dart
const LongPressDraggable({
  Key? key,
  required Widget child,
  required Widget feedback,
  T? data,
  Axis? axis,
  Widget? childWhenDragging,
  Offset feedbackOffset,
  DragAnchorStrategy dragAnchorStrategy,
  int? maxSimultaneousDrags,
  VoidCallback? onDragStarted,
  DragUpdateCallback? onDragUpdate,
  DraggableCanceledCallback? onDraggableCanceled,
  DragEndCallback? onDragEnd,
  VoidCallback? onDragCompleted,
  bool hapticFeedbackOnStart = true,
  bool ignoringFeedbackSemantics,
  bool ignoringFeedbackPointer,
  Duration delay = kLongPressTimeout,
  AllowedButtonsFilter? allowedButtonsFilter,
  HitTestBehavior hitTestBehavior,
  bool rootOverlay,
})
```

Creates a widget that can be dragged starting from long press.

If [maxSimultaneousDrags] is non-null, it must be non-negative.

## 实例属性

### delay
The duration that a user has to press down before a long press is registered.

Defaults to [kLongPressTimeout].

### hapticFeedbackOnStart
Whether haptic feedback should be triggered on drag start.

