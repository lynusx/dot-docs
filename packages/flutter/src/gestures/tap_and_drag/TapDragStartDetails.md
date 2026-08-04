---
title: TapDragStartDetails
slug: TapDragStartDetails-class
---

Details for [GestureTapDragStartCallback], such as the number of consecutive taps.

See also:

- [BaseTapAndDragGestureRecognizer], which passes this information to its [BaseTapAndDragGestureRecognizer.onDragStart] callback.
- [TapDragDownDetails], the details for [GestureTapDragDownCallback].
- [TapDragUpDetails], the details for [GestureTapDragUpCallback].
- [TapDragUpdateDetails], the details for [GestureTapDragUpdateCallback].
- [TapDragEndDetails], the details for [GestureTapDragEndCallback].

## 构造函数

### new

```dart
TapDragStartDetails({
  required Offset globalPosition,
  required Offset localPosition,
  Duration? sourceTimeStamp,
  PointerDeviceKind? kind,
  required int consecutiveTapCount,
})
```

Creates details for a [GestureTapDragStartCallback].

## 实例属性

### consecutiveTapCount
If this tap is in a series of taps, then this value represents the number in the series this tap is.

### globalPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### kind
The kind of the device that initiated the event.

### localPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

### sourceTimeStamp
Recorded timestamp of the source pointer event that triggered the drag event.

Could be null if triggered from proxied events such as accessibility.

