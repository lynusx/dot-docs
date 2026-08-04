---
title: ScaleStartDetails
slug: ScaleStartDetails-class
---

Details for [GestureScaleStartCallback].

## 构造函数

### new

```dart
ScaleStartDetails({
  Offset focalPoint = Offset.zero,
  Offset? localFocalPoint,
  int pointerCount = 0,
  Duration? sourceTimeStamp,
  PointerDeviceKind? kind,
})
```

Creates details for [GestureScaleStartCallback].

## 实例属性

### focalPoint
The initial focal point of the pointers in contact with the screen.

Reported in global coordinates.

See also:

- [localFocalPoint], which is the same value reported in local coordinates.

### kind
The kind of the device that initiated the event.

If multiple pointers are touching the screen, the kind of the pointer device that first initiated the event is used.

### localFocalPoint
The initial focal point of the pointers in contact with the screen.

Reported in local coordinates. Defaults to [focalPoint] if not set in the constructor.

See also:

- [focalPoint], which is the same value reported in global coordinates.

### pointerCount
The number of pointers being tracked by the gesture recognizer.

Typically this is the number of fingers being used to pan the widget using the gesture recognizer.

### sourceTimeStamp
Recorded timestamp of the source pointer event that triggered the scale event.

Could be null if triggered from proxied events such as accessibility.

