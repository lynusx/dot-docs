---
title: VelocityEstimate
slug: VelocityEstimate-class
---

一个二维速度估计值。

VelocityEstimate 由 [VelocityTracker.getVelocityEstimate] 计算得出。其 [confidence] 衡量速度跟踪器的位置数据与一条直线的拟合程度，[duration] 是用于计算速度的第一个和最后一个位置样本之间经过的时间，[offset] 同样是第一个和最后一个位置之间的差值。

另请参阅：

- [VelocityTracker]，用于计算 [VelocityEstimate]。
- [Velocity]，只封装了一个速度向量，并提供了一些实用的速度运算。

## 构造函数

### new

```dart
const VelocityEstimate({
  required Offset pixelsPerSecond,
  required double confidence,
  required Duration duration,
  required Offset offset,
})
```

创建一个二维速度估计值。

## 实例属性

### confidence

一个介于 0.0 到 1.0 之间的值，表示 [VelocityTracker] 将其位置数据拟合为一条直线的程度。

此属性值为 1.0 表示拟合完美，为 0.0 表示拟合效果差。

### duration

用于计算 [pixelsPerSecond] 的第一个和最后一个位置样本之间经过的时间。

### offset

用于计算 [pixelsPerSecond] 的第一个和最后一个位置样本之间的差值。

### pixelsPerSecond

x 方向和 y 方向上速度的每秒像素数。
