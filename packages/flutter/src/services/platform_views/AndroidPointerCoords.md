---
title: AndroidPointerCoords
slug: AndroidPointerCoords-class
---

Position information for an Android pointer.

A Dart version of Android's [MotionEvent.PointerCoords](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords).

## 构造函数

### new

```dart
const AndroidPointerCoords({
  required double orientation,
  required double pressure,
  required double size,
  required double toolMajor,
  required double toolMinor,
  required double touchMajor,
  required double touchMinor,
  required double x,
  required double y,
})
```

Creates an AndroidPointerCoords.

## 实例属性

### orientation
The orientation of the touch area and tool area in radians clockwise from vertical.

See Android's [MotionEvent.PointerCoords#orientation](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords.html#orientation).

### pressure
A normalized value that describes the pressure applied to the device by a finger or other tool.

See Android's [MotionEvent.PointerCoords#pressure](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords.html#pressure).

### size
A normalized value that describes the approximate size of the pointer touch area in relation to the maximum detectable size of the device.

See Android's [MotionEvent.PointerCoords#size](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords.html#size).

### toolMajor
See Android's [MotionEvent.PointerCoords#toolMajor](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords.html#toolMajor).

### toolMinor
See Android's [MotionEvent.PointerCoords#toolMinor](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords.html#toolMinor).

### touchMajor
See Android's [MotionEvent.PointerCoords#touchMajor](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords.html#touchMajor).

### touchMinor
See Android's [MotionEvent.PointerCoords#touchMinor](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords.html#touchMinor).

### x
The X component of the pointer movement.

See Android's [MotionEvent.PointerCoords#x](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords.html#x).

### y
The Y component of the pointer movement.

See Android's [MotionEvent.PointerCoords#y](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords.html#y).

