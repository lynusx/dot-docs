---
title: DragUpdateDetails
slug: DragUpdateDetails-class
---

Details object for callbacks that use [GestureDragUpdateCallback].

See also:

- [DragGestureRecognizer.onUpdate], which uses [GestureDragUpdateCallback].
- [DragDownDetails], the details for [GestureDragDownCallback].
- [DragStartDetails], the details for [GestureDragStartCallback].
- [DragEndDetails], the details for [GestureDragEndCallback].

## 构造函数

### new

```dart
DragUpdateDetails({
  required Offset globalPosition,
  Offset? localPosition,
  Duration? sourceTimeStamp,
  Offset delta = Offset.zero,
  double? primaryDelta,
  PointerDeviceKind? kind,
})
```

Creates details for a [GestureDragUpdateCallback].

If [primaryDelta] is non-null, then its value must match one of the coordinates of [delta] and the other coordinate must be zero.

## 实例属性

### delta
The amount the pointer has moved in the coordinate space of the event receiver since the previous update.

If the [GestureDragUpdateCallback] is for a one-dimensional drag (e.g., a horizontal or vertical drag), then this offset contains only the delta in that direction (i.e., the coordinate in the other direction is zero).

Defaults to zero if not specified in the constructor.

### globalPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### kind
The kind of the device that initiated the event.

### localPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

### primaryDelta
The amount the pointer has moved along the primary axis in the coordinate space of the event receiver since the previous update.

If the [GestureDragUpdateCallback] is for a one-dimensional drag (e.g., a horizontal or vertical drag), then this value contains the component of [delta] along the primary axis (e.g., horizontal or vertical, respectively). Otherwise, if the [GestureDragUpdateCallback] is for a two-dimensional drag (e.g., a pan), then this value is null.

Defaults to null if not specified in the constructor.

### sourceTimeStamp
Recorded timestamp of the source pointer event that triggered the drag event.

Could be null if triggered from proxied events such as accessibility.

