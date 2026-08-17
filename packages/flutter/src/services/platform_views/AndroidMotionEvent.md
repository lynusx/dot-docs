---
title: AndroidMotionEvent
slug: AndroidMotionEvent-class
---

Android [MotionEvent](https://developer.android.com/reference/android/view/MotionEvent) 的 Dart 版本。

当 Flutter 接收到一个事件、并判定该事件应由某个平台视图（而非其他 Flutter 组件）处理时，[AndroidViewController] 会使用此类来描述转发给该平台视图的指针事件。

另请参阅：

- [AndroidViewController.sendMotionEvent]，可用于显式发送一个 [AndroidMotionEvent]。

## 构造函数

### new

```dart
AndroidMotionEvent({
  required int downTime,
  required int eventTime,
  required int action,
  required int pointerCount,
  required List<AndroidPointerProperties> pointerProperties,
  required List<AndroidPointerCoords> pointerCoords,
  required int metaState,
  required int buttonState,
  required double xPrecision,
  required double yPrecision,
  required int deviceId,
  required int edgeFlags,
  required int source,
  required int flags,
  required int motionEventId,
})
```

创建一个 AndroidMotionEvent。

## 实例属性

### action

表示所执行操作种类的值。

参见 Android 的 [MotionEvent#getAction](<https://developer.android.com/reference/android/view/MotionEvent.html#getAction()>)。

### buttonState

当前所有被按下的按钮（例如鼠标或触控笔按钮）的状态。

参见 Android 的 [MotionEvent#getButtonState](<https://developer.android.com/reference/android/view/MotionEvent.html#getButtonState()>)。

### deviceId

参见 Android 的 [MotionEvent#getDeviceId](<https://developer.android.com/reference/android/view/MotionEvent.html#getDeviceId()>)。

### downTime

用户最初按下、从而开始一系列位置事件时的时间（毫秒），相对于某个任意的时间线。

参见 Android 的 [MotionEvent#getDownTime](<https://developer.android.com/reference/android/view/MotionEvent.html#getDownTime()>)。

### edgeFlags

一个位字段，指示此 MotionEvent 触碰了哪些边缘（如果有的话）。

参见 Android 的 [MotionEvent#getEdgeFlags](<https://developer.android.com/reference/android/view/MotionEvent.html#getEdgeFlags()>)。

### eventTime

此事件发生的时间，相对于某个任意的时间线。

参见 Android 的 [MotionEvent#getEventTime](<https://developer.android.com/reference/android/view/MotionEvent.html#getEventTime()>)。

### flags

参见 Android 的 [MotionEvent#getFlags](<https://developer.android.com/reference/android/view/MotionEvent.html#getFlags()>)。

### metaState

事件生成时生效的所有 meta / 修饰键的状态。

参见 Android 的 [MotionEvent#getMetaState](<https://developer.android.com/reference/android/view/MotionEvent.html#getMetaState()>)。

### motionEventId

用于在 Flutter 引擎中唯一标识此 [MotionEvent](https://developer.android.com/reference/android/view/MotionEvent.html)。

### pointerCoords

此事件中每个指针对应的 [AndroidPointerCoords] 列表。

### pointerCount

此事件中包含的指针数量。此值必须与 `pointerProperties` 和 `pointerCoords` 的长度相等。

参见 Android 的 [MotionEvent#getPointerCount](<https://developer.android.com/reference/android/view/MotionEvent.html#getPointerCount()>)。

### pointerProperties

此事件中每个指针对应的 [AndroidPointerProperties] 列表。

### source

此事件的来源（例如触控板或触控笔）。

参见 Android 的 [MotionEvent#getSource](<https://developer.android.com/reference/android/view/MotionEvent.html#getSource()>)。

### xPrecision

所报告的 X 坐标的精度，以物理像素为单位。

参见 Android 的 [MotionEvent#getXPrecision](<https://developer.android.com/reference/android/view/MotionEvent.html#getXPrecision()>)。

### yPrecision

所报告的 Y 坐标的精度，以物理像素为单位。

参见 Android 的 [MotionEvent#getYPrecision](<https://developer.android.com/reference/android/view/MotionEvent.html#getYPrecision()>)。
