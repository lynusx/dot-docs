---
title: AndroidPointerCoords
slug: AndroidPointerCoords-class
---

Android 指针的位置信息。

Android [MotionEvent.PointerCoords](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords) 的 Dart 版本。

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

创建一个 AndroidPointerCoords。

## 实例属性

### orientation

触摸区域和工具区域的方向，以相对垂直方向顺时针方向的弧度表示。

参见 Android 的 [MotionEvent.PointerCoords#orientation](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords.html#orientation)。

### pressure

一个归一化的值，描述手指或其他工具施加在设备上的压力。

参见 Android 的 [MotionEvent.PointerCoords#pressure](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords.html#pressure)。

### size

一个归一化的值，描述指针触摸区域相对于设备可检测最大尺寸的大致大小。

参见 Android 的 [MotionEvent.PointerCoords#size](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords.html#size)。

### toolMajor

参见 Android 的 [MotionEvent.PointerCoords#toolMajor](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords.html#toolMajor)。

### toolMinor

参见 Android 的 [MotionEvent.PointerCoords#toolMinor](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords.html#toolMinor)。

### touchMajor

参见 Android 的 [MotionEvent.PointerCoords#touchMajor](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords.html#touchMajor)。

### touchMinor

参见 Android 的 [MotionEvent.PointerCoords#touchMinor](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords.html#touchMinor)。

### x

指针移动的 X 分量。

参见 Android 的 [MotionEvent.PointerCoords#x](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords.html#x)。

### y

指针移动的 Y 分量。

参见 Android 的 [MotionEvent.PointerCoords#y](https://developer.android.com/reference/android/view/MotionEvent.PointerCoords.html#y)。
