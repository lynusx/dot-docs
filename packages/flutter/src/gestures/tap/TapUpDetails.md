---
title: TapUpDetails
slug: TapUpDetails-class
---

Details for [GestureTapUpCallback], such as position.

See also:

- [GestureDetector.onTapUp], which receives this information.
- [TapGestureRecognizer], which passes this information to one of its callbacks.

## 构造函数

### new

```dart
TapUpDetails({
  Offset globalPosition = Offset.zero,
  Offset? localPosition,
  required PointerDeviceKind kind,
})
```

Creates a [TapUpDetails] data object.

## 实例属性

### globalPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### kind
The kind of the device that initiated the event.

### localPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

