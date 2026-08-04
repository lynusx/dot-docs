---
title: TapDownDetails
slug: TapDownDetails-class
---

Details for [GestureTapDownCallback], such as position.

See also:

- [GestureDetector.onTapDown], which receives this information.
- [TapGestureRecognizer], which passes this information to one of its callbacks.

## 构造函数

### new

```dart
TapDownDetails({
  Offset globalPosition = Offset.zero,
  Offset? localPosition,
  PointerDeviceKind? kind,
})
```

Creates details for a [GestureTapDownCallback].

## 实例属性

### globalPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### kind
The kind of the device that initiated the event.

### localPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

