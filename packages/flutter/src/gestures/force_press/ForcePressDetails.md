---
title: ForcePressDetails
slug: ForcePressDetails-class
---

Details object for callbacks that use [GestureForcePressStartCallback], [GestureForcePressPeakCallback], [GestureForcePressEndCallback] or [GestureForcePressUpdateCallback].

See also:

- [ForcePressGestureRecognizer.onStart], [ForcePressGestureRecognizer.onPeak], [ForcePressGestureRecognizer.onEnd], and [ForcePressGestureRecognizer.onUpdate] which use [ForcePressDetails].

## 构造函数

### new

```dart
ForcePressDetails({
  required Offset globalPosition,
  Offset? localPosition,
  required double pressure,
})
```

Creates details for a [GestureForcePressStartCallback], [GestureForcePressPeakCallback] or [GestureForcePressEndCallback].

## 实例属性

### globalPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### localPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

### pressure
The pressure of the pointer on the screen.

