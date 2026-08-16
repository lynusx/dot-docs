---
title: LongPressDraggable
slug: LongPressDraggable-class
---

使其子组件在长按后即可开始拖拽。

另请参阅：

- [Draggable]，与 [LongPressDraggable] 组件类似，但会立即触发。
- [DragTarget]，一个在 [Draggable] 组件被放下时接收数据的组件。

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

创建一个在长按后即可开始拖拽的组件。

如果 [maxSimultaneousDrags] 不为 null，则必须为非负数。

## 实例属性

### delay

用户需要按住多久才会被识别为一次长按。

默认值为 [kLongPressTimeout]。

### hapticFeedbackOnStart

拖拽开始时是否应触发触感反馈。
