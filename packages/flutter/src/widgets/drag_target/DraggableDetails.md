---
title: DraggableDetails
slug: DraggableDetails-class
---

Represents the details when a specific pointer event occurred on the [Draggable].

This includes the [Velocity] at which the pointer was moving and [Offset] when the draggable event occurred, and whether its [DragTarget] accepted it.

Also, this is the details object for callbacks that use [DragEndCallback].

## 构造函数

### new

```dart
DraggableDetails({
  bool wasAccepted = false,
  required Velocity velocity,
  required Offset offset,
})
```

Creates details for a [DraggableDetails].

If [wasAccepted] is not specified, it will default to `false`.

The [velocity] or [offset] arguments must not be `null`.

## 实例属性

### offset
The global position when the specific pointer event occurred on the draggable.

### velocity
The velocity at which the pointer was moving when the specific pointer event occurred on the draggable.

### wasAccepted
Determines whether the [DragTarget] accepted this draggable.

