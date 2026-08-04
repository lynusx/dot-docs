---
title: ScaleUpdateDetails
slug: ScaleUpdateDetails-class
---

Details for [GestureScaleUpdateCallback].

## 构造函数

### new

```dart
ScaleUpdateDetails({
  Offset focalPoint = Offset.zero,
  Offset? localFocalPoint,
  double scale = 1.0,
  double horizontalScale = 1.0,
  double verticalScale = 1.0,
  double rotation = 0.0,
  int pointerCount = 0,
  Offset focalPointDelta = Offset.zero,
  Duration? sourceTimeStamp,
})
```

Creates details for [GestureScaleUpdateCallback].

The [scale], [horizontalScale], and [verticalScale] arguments must be greater than or equal to zero.

## 实例属性

### focalPoint
The focal point of the pointers in contact with the screen.

Reported in global coordinates.

See also:

- [localFocalPoint], which is the same value reported in local coordinates.

### focalPointDelta
The amount the gesture's focal point has moved in the coordinate space of the event receiver since the previous update.

Defaults to zero if not specified in the constructor.

### horizontalScale
The scale implied by the average distance along the horizontal axis between the pointers in contact with the screen.

This value must be greater than or equal to zero.

See also:

- [scale], which is the general scale implied by the pointers.
- [verticalScale], which is the scale along the vertical axis.

### localFocalPoint
The focal point of the pointers in contact with the screen.

Reported in local coordinates. Defaults to [focalPoint] if not set in the constructor.

See also:

- [focalPoint], which is the same value reported in global coordinates.

### pointerCount
The number of pointers being tracked by the gesture recognizer.

Typically this is the number of fingers being used to pan the widget using the gesture recognizer. Due to platform limitations, trackpad gestures count as two fingers even if more than two fingers are used.

### rotation
The angle implied by the first two pointers to enter in contact with the screen.

Expressed in radians.

### scale
The scale implied by the average distance between the pointers in contact with the screen.

This value must be greater than or equal to zero.

See also:

- [horizontalScale], which is the scale along the horizontal axis.
- [verticalScale], which is the scale along the vertical axis.

### sourceTimeStamp
Recorded timestamp of the source pointer event that triggered the scale event.

Could be null if triggered from proxied events such as accessibility.

### verticalScale
The scale implied by the average distance along the vertical axis between the pointers in contact with the screen.

This value must be greater than or equal to zero.

See also:

- [scale], which is the general scale implied by the pointers.
- [horizontalScale], which is the scale along the horizontal axis.

