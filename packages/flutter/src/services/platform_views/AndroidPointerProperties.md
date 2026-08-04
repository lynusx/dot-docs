---
title: AndroidPointerProperties
slug: AndroidPointerProperties-class
---

Properties of an Android pointer.

A Dart version of Android's [MotionEvent.PointerProperties](https://developer.android.com/reference/android/view/MotionEvent.PointerProperties).

## 构造函数

### new

```dart
const AndroidPointerProperties({required int id, required int toolType})
```

Creates an [AndroidPointerProperties] object.

## 静态属性

### kToolTypeEraser
Value for `toolType` when the tool type is an eraser.

### kToolTypeFinger
Value for `toolType` when the tool type is a finger.

### kToolTypeMouse
Value for `toolType` when the tool type is a mouse.

### kToolTypeStylus
Value for `toolType` when the tool type is a stylus.

### kToolTypeUnknown
Value for `toolType` when the tool type is unknown.

## 实例属性

### id
See Android's [MotionEvent.PointerProperties#id](https://developer.android.com/reference/android/view/MotionEvent.PointerProperties.html#id).

### toolType
The type of tool used to make contact such as a finger or stylus, if known. See Android's [MotionEvent.PointerProperties#toolType](https://developer.android.com/reference/android/view/MotionEvent.PointerProperties.html#toolType).

