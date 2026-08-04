---
title: DragEndDetails
slug: DragEndDetails-class
---

Details object for callbacks that use [GestureDragEndCallback].

See also:

- [DragGestureRecognizer.onEnd], which uses [GestureDragEndCallback].
- [DragDownDetails], the details for [GestureDragDownCallback].
- [DragStartDetails], the details for [GestureDragStartCallback].
- [DragUpdateDetails], the details for [GestureDragUpdateCallback].

## 构造函数

### new

```dart
DragEndDetails({
  Offset globalPosition = Offset.zero,
  Offset? localPosition,
  Velocity velocity = Velocity.zero,
  double? primaryVelocity,
})
```

Creates details for a [GestureDragEndCallback].

If [primaryVelocity] is non-null, its value must match one of the coordinates of `velocity.pixelsPerSecond` and the other coordinate must be zero.

## 实例属性

### globalPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### localPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

### primaryVelocity
The velocity the pointer was moving along the primary axis when it stopped contacting the screen, in logical pixels per second.

If the [GestureDragEndCallback] is for a one-dimensional drag (e.g., a horizontal or vertical drag), then this value contains the component of [velocity] along the primary axis (e.g., horizontal or vertical, respectively). Otherwise, if the [GestureDragEndCallback] is for a two-dimensional drag (e.g., a pan), then this value is null.

Defaults to null if not specified in the constructor.

### velocity
The velocity the pointer was moving when it stopped contacting the screen.

Defaults to zero if not specified in the constructor.

