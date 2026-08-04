---
title: ScaleEndDetails
slug: ScaleEndDetails-class
---

Details for [GestureScaleEndCallback].

## 构造函数

### new

```dart
ScaleEndDetails({
  Velocity velocity = Velocity.zero,
  double scaleVelocity = 0,
  int pointerCount = 0,
})
```

Creates details for [GestureScaleEndCallback].

## 实例属性

### pointerCount
The number of pointers being tracked by the gesture recognizer.

Typically this is the number of fingers being used to pan the widget using the gesture recognizer.

### scaleVelocity
The final velocity of the scale factor reported by the gesture.

### velocity
The velocity of the last pointer to be lifted off of the screen.

