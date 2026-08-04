---
title: LongPressDownDetails
slug: LongPressDownDetails-class
---

Details for callbacks that use [GestureLongPressDownCallback].

See also:

- [LongPressGestureRecognizer.onLongPressDown], whose callback passes these details.
- [LongPressGestureRecognizer.onSecondaryLongPressDown], whose callback passes these details.
- [LongPressGestureRecognizer.onTertiaryLongPressDown], whose callback passes these details.

## 构造函数

### new

```dart
const LongPressDownDetails({
  Offset globalPosition = Offset.zero,
  Offset? localPosition,
  PointerDeviceKind? kind,
})
```

Creates the details for a [GestureLongPressDownCallback].

If the `localPosition` argument is not specified, it will default to the global position.

## 实例属性

### globalPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### kind
The kind of the device that initiated the event.

### localPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

