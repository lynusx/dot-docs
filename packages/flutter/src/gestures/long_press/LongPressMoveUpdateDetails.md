---
title: LongPressMoveUpdateDetails
slug: LongPressMoveUpdateDetails-class
---

Details for callbacks that use [GestureLongPressMoveUpdateCallback].

See also:

- [LongPressGestureRecognizer.onLongPressMoveUpdate], which uses [GestureLongPressMoveUpdateCallback].
- [LongPressEndDetails], the details for [GestureLongPressEndCallback]
- [LongPressStartDetails], the details for [GestureLongPressStartCallback].

## 构造函数

### new

```dart
const LongPressMoveUpdateDetails({
  Offset globalPosition = Offset.zero,
  Offset? localPosition,
  Offset offsetFromOrigin = Offset.zero,
  Offset? localOffsetFromOrigin,
})
```

Creates the details for a [GestureLongPressMoveUpdateCallback].

## 实例属性

### globalPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### localOffsetFromOrigin
A local delta offset from the point where the long press drag initially contacted the screen to the point where the pointer is currently located (the present [localPosition]) when this callback is triggered.

### localPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

### offsetFromOrigin
A delta offset from the point where the long press drag initially contacted the screen to the point where the pointer is currently located (the present [globalPosition]) when this callback is triggered.

