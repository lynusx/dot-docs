---
title: ScaleEndDetails
slug: ScaleEndDetails-class
---

[GestureScaleEndCallback] 的详情。

## 构造函数

### new

```dart
ScaleEndDetails({
  Velocity velocity = Velocity.zero,
  double scaleVelocity = 0,
  int pointerCount = 0,
})
```

为 [GestureScaleEndCallback] 创建详情。

## 实例属性

### pointerCount

该手势识别器正在追踪的指针数量。

通常是使用该手势识别器平移组件时所使用的手指数量。

### scaleVelocity

该手势报告的缩放比例的最终速度。

### velocity

最后一个离开屏幕的指针的速度。
