---
title: TapDragEndDetails
slug: TapDragEndDetails-class
---

Details for [GestureTapDragEndCallback], such as the number of consecutive taps.

See also:

- [BaseTapAndDragGestureRecognizer], which passes this information to its [BaseTapAndDragGestureRecognizer.onDragEnd] callback.
- [TapDragDownDetails], the details for [GestureTapDragDownCallback].
- [TapDragUpDetails], the details for [GestureTapDragUpCallback].
- [TapDragStartDetails], the details for [GestureTapDragStartCallback].
- [TapDragUpdateDetails], the details for [GestureTapDragUpdateCallback].

## 构造函数

### new

```dart
TapDragEndDetails({
  Offset globalPosition = Offset.zero,
  Offset? localPosition,
  Velocity velocity = Velocity.zero,
  double? primaryVelocity,
  required int consecutiveTapCount,
})
```

Creates details for a [GestureTapDragEndCallback].

## 实例属性

### consecutiveTapCount
If this tap is in a series of taps, then this value represents the number in the series this tap is.

### globalPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### localPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

### primaryVelocity
The velocity the pointer was moving along the primary axis when it stopped contacting the screen, in logical pixels per second.

If the [GestureTapDragEndCallback] is for a one-dimensional drag (e.g., a horizontal or vertical drag), then this value contains the component of [velocity] along the primary axis (e.g., horizontal or vertical, respectively). Otherwise, if the [GestureTapDragEndCallback] is for a two-dimensional drag (e.g., a pan), then this value is null.

Defaults to null if not specified in the constructor.

### velocity
The velocity the pointer was moving when it stopped contacting the screen.

Defaults to zero if not specified in the constructor.

