---
title: TapDragUpDetails
slug: TapDragUpDetails-class
---

Details for [GestureTapDragUpCallback], such as the number of consecutive taps.

See also:

- [BaseTapAndDragGestureRecognizer], which passes this information to its [BaseTapAndDragGestureRecognizer.onTapUp] callback.
- [TapDragDownDetails], the details for [GestureTapDragDownCallback].
- [TapDragStartDetails], the details for [GestureTapDragStartCallback].
- [TapDragUpdateDetails], the details for [GestureTapDragUpdateCallback].
- [TapDragEndDetails], the details for [GestureTapDragEndCallback].

## 构造函数

### new

```dart
TapDragUpDetails({
  required Offset globalPosition,
  required Offset localPosition,
  required PointerDeviceKind kind,
  required int consecutiveTapCount,
})
```

Creates details for a [GestureTapDragUpCallback].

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

