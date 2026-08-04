---
title: TapDragUpdateDetails
slug: TapDragUpdateDetails-class
---

Details for [GestureTapDragUpdateCallback], such as the number of consecutive taps.

See also:

- [BaseTapAndDragGestureRecognizer], which passes this information to its [BaseTapAndDragGestureRecognizer.onDragUpdate] callback.
- [TapDragDownDetails], the details for [GestureTapDragDownCallback].
- [TapDragUpDetails], the details for [GestureTapDragUpCallback].
- [TapDragStartDetails], the details for [GestureTapDragStartCallback].
- [TapDragEndDetails], the details for [GestureTapDragEndCallback].

## 构造函数

### new

```dart
TapDragUpdateDetails({
  required Offset globalPosition,
  required Offset localPosition,
  Duration? sourceTimeStamp,
  Offset delta = Offset.zero,
  double? primaryDelta,
  PointerDeviceKind? kind,
  required Offset offsetFromOrigin,
  required Offset localOffsetFromOrigin,
  required int consecutiveTapCount,
})
```

Creates details for a [GestureTapDragUpdateCallback].

If [primaryDelta] is non-null, then its value must match one of the coordinates of [delta] and the other coordinate must be zero.

## 实例属性

### consecutiveTapCount
If this tap is in a series of taps, then this value represents the number in the series this tap is.

### delta
The amount the pointer has moved in the coordinate space of the event receiver since the previous update.

If the [GestureTapDragUpdateCallback] is for a one-dimensional drag (e.g., a horizontal or vertical drag), then this offset contains only the delta in that direction (i.e., the coordinate in the other direction is zero).

Defaults to zero if not specified in the constructor.

### globalPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### kind
The kind of the device that initiated the event.

### localOffsetFromOrigin
A local delta offset from the point where the drag initially contacted the screen to the point where the pointer is currently located in local coordinates (the present [localPosition]) when this callback is triggered.

When considering a [GestureRecognizer] that tracks the number of consecutive taps, this offset is associated with the most recent [PointerDownEvent] that occurred.

### localPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

### offsetFromOrigin
A delta offset from the point where the drag initially contacted the screen to the point where the pointer is currently located in global coordinates (the present [globalPosition]) when this callback is triggered.

When considering a [GestureRecognizer] that tracks the number of consecutive taps, this offset is associated with the most recent [PointerDownEvent] that occurred.

### primaryDelta
The amount the pointer has moved along the primary axis in the coordinate space of the event receiver since the previous update.

If the [GestureTapDragUpdateCallback] is for a one-dimensional drag (e.g., a horizontal or vertical drag), then this value contains the component of [delta] along the primary axis (e.g., horizontal or vertical, respectively). Otherwise, if the [GestureTapDragUpdateCallback] is for a two-dimensional drag (e.g., a pan), then this value is null.

Defaults to null if not specified in the constructor.

### sourceTimeStamp
Recorded timestamp of the source pointer event that triggered the drag event.

Could be null if triggered from proxied events such as accessibility.

