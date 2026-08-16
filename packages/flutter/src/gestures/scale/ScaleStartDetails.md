---
title: ScaleStartDetails
slug: ScaleStartDetails-class
---

[GestureScaleStartCallback] 的详情。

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

为 [GestureScaleStartCallback] 创建详情。

## 实例属性

### focalPoint

接触屏幕的指针的初始焦点。

以全局坐标形式报告。

另请参阅：

- [localFocalPoint]，以本地坐标形式报告的同一个值。

### kind

触发该事件的设备类型。

如果有多个指针接触屏幕，则使用最先触发该事件的指针设备的类型。

### localFocalPoint

接触屏幕的指针的初始焦点。

以本地坐标形式报告。如果构造函数中未设置，则默认为 [focalPoint]。

另请参阅：

- [focalPoint]，以全局坐标形式报告的同一个值。

### pointerCount

该手势识别器正在追踪的指针数量。

通常是使用该手势识别器平移组件时所使用的手指数量。

### sourceTimeStamp

触发该缩放事件的源指针事件所记录的时间戳。

如果该事件由无障碍功能等代理事件触发，则可能为 null。
