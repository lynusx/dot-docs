---
title: Tangent
slug: Tangent-class
---

切线的几何描述：某一点处的角度。

另请参阅：

- [PathMetric.getTangentForOffset]，返回沿路径某个偏移处的切线。

## 构造函数

### new

```dart
const Tangent(Offset position, Offset vector)
```

使用给定的值创建一个 [Tangent]。

参数不能为空。

### fromAngle

```dart
Tangent.fromAngle(Offset position, double angle)
```

基于角度而非向量创建一个 [Tangent]。

[vector] 会被计算为给定角度下的单位向量，该角度按从 x 轴顺时针方向的弧度解读。

## 实例属性

### angle

无设置器（no setter）
曲线在 [position] 处的方向。

与 [PathMetric.getTangentForOffset] 搭配使用时，这是曲线上沿路径给定偏移处的角度（即曲线在 [position] 处的方向）。

此值以弧度表示，0.0 表示沿 x 轴正方向，正数表示朝 y 轴负方向偏转（即顺时针方向），负数表示朝 y 轴正方向偏转（即逆时针方向）。

### position

该切线的位置。

与 [PathMetric.getTangentForOffset] 搭配使用时，这表示沿路径给定偏移所对应的精确位置。

### vector

曲线在 [position] 处的向量。

与 [PathMetric.getTangentForOffset] 搭配使用时，这是曲线上沿路径给定偏移处的向量（即曲线在 [position] 处的方向）。
