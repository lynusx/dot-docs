---
title: SerialTapDownDetails
slug: SerialTapDownDetails-class
---

Details for [GestureSerialTapDownCallback], such as the tap count within the series.

See also:

- [SerialTapGestureRecognizer], which passes this information to its [SerialTapGestureRecognizer.onSerialTapDown] callback.

## 构造函数

### new

```dart
SerialTapDownDetails({
  Offset globalPosition = Offset.zero,
  Offset? localPosition,
  required PointerDeviceKind kind,
  int buttons = 0,
  int count = 1,
})
```

Creates details for a [GestureSerialTapDownCallback].

The `count` argument must be greater than zero.

## 实例属性

### buttons
Which buttons were pressed when the pointer contacted the screen.

See also:

- [PointerEvent.buttons], which this field reflects.

### count
The number of consecutive taps that this "tap down" represents.

This value will always be greater than zero. When the first pointer in a possible series contacts the screen, this value will be `1`, the second tap in a double-tap will be `2`, and so on.

If a tap is determined to not be in the same series as the tap that preceded it (e.g. because too much time elapsed between the two taps or the two taps had too much distance between them), then this count will reset back to `1`, and a new series will have begun.

### globalPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.globalPosition}

### kind
The kind of the device that initiated the event.

### localPosition
override
{@macro flutter.gestures.gesturedetails.PositionedGestureDetails.localPosition}

