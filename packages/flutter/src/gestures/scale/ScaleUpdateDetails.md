---
title: ScaleUpdateDetails
slug: ScaleUpdateDetails-class
---

[GestureScaleUpdateCallback] 的详情。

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

为 [GestureScaleUpdateCallback] 创建详情。

[scale]、[horizontalScale] 和 [verticalScale] 参数必须大于或等于 0。

## 实例属性

### focalPoint

接触屏幕的指针的焦点。

以全局坐标形式报告。

另请参阅：

- [localFocalPoint]，以本地坐标形式报告的同一个值。

### focalPointDelta

自上次更新以来，该手势的焦点在事件接收者的坐标空间中移动的量。

如果构造函数中未指定，默认为零。

### horizontalScale

由接触屏幕的指针沿水平轴方向的平均距离所推算出的缩放比例。

该值必须大于或等于 0。

另请参阅：

- [scale]，由指针推算出的整体缩放比例。
- [verticalScale]，沿垂直轴方向的缩放比例。

### localFocalPoint

接触屏幕的指针的焦点。

以本地坐标形式报告。如果构造函数中未设置，则默认为 [focalPoint]。

另请参阅：

- [focalPoint]，以全局坐标形式报告的同一个值。

### pointerCount

该手势识别器正在追踪的指针数量。

通常是使用该手势识别器平移组件时所使用的手指数量。由于平台限制，即使实际使用了两根以上手指，触控板手势也会被计为两根手指。

### rotation

由最先接触屏幕的两个指针所推算出的角度。

以弧度表示。

### scale

由接触屏幕的指针之间的平均距离所推算出的缩放比例。

该值必须大于或等于 0。

另请参阅：

- [horizontalScale]，沿水平轴方向的缩放比例。
- [verticalScale]，沿垂直轴方向的缩放比例。

### sourceTimeStamp

触发该缩放事件的源指针事件所记录的时间戳。

如果该事件由无障碍功能等代理事件触发，则可能为 null。

### verticalScale

由接触屏幕的指针沿垂直轴方向的平均距离所推算出的缩放比例。

该值必须大于或等于 0。

另请参阅：

- [scale]，由指针推算出的整体缩放比例。
- [horizontalScale]，沿水平轴方向的缩放比例。
