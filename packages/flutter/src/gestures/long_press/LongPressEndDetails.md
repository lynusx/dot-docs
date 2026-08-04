---
title: LongPressEndDetails
slug: LongPressEndDetails-class
---

Details for callbacks that use [GestureLongPressEndCallback].

See also:

- [LongPressGestureRecognizer.onLongPressEnd], which uses [GestureLongPressEndCallback].
- [LongPressMoveUpdateDetails], the details for [GestureLongPressMoveUpdateCallback].
- [LongPressStartDetails], the details for [GestureLongPressStartCallback].

## 构造函数

### new

```dart
const LongPressEndDetails({
  Offset globalPosition = Offset.zero,
  Offset? localPosition,
  Velocity velocity = Velocity.zero,
})
```

Creates the details for a [GestureLongPressEndCallback].

## 实例属性

### globalPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### localPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

### velocity
The pointer's velocity when it stopped contacting the screen.

Defaults to zero if not specified in the constructor.

