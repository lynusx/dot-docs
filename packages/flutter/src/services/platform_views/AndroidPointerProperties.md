---
title: AndroidPointerProperties
slug: AndroidPointerProperties-class
---

Android 指针的属性。

Android [MotionEvent.PointerProperties](https://developer.android.com/reference/android/view/MotionEvent.PointerProperties) 的 Dart 版本。

## 构造函数

### new

```dart
const AndroidPointerProperties({required int id, required int toolType})
```

创建一个 [AndroidPointerProperties] 对象。

## 静态属性

### kToolTypeEraser

当工具类型为橡皮擦时，`toolType` 的取值。

### kToolTypeFinger

当工具类型为手指时，`toolType` 的取值。

### kToolTypeMouse

当工具类型为鼠标时，`toolType` 的取值。

### kToolTypeStylus

当工具类型为触控笔时，`toolType` 的取值。

### kToolTypeUnknown

当工具类型未知时，`toolType` 的取值。

## 实例属性

### id

参见 Android 的 [MotionEvent.PointerProperties#id](https://developer.android.com/reference/android/view/MotionEvent.PointerProperties.html#id)。

### toolType

用于接触的工具类型（例如手指或触控笔），如果已知的话。参见 Android 的 [MotionEvent.PointerProperties#toolType](https://developer.android.com/reference/android/view/MotionEvent.PointerProperties.html#toolType)。
