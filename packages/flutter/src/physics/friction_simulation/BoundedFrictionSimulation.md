---
title: BoundedFrictionSimulation
slug: BoundedFrictionSimulation-class
---

一个 [FrictionSimulation]，将建模的粒子限制在特定的取值范围内。

只有位置会被限制。一旦粒子到达边界，速度 [dx] 仍会继续报告未受限制的模拟速度。

## 构造函数

### new

```dart
BoundedFrictionSimulation(
  double drag,
  double position,
  double velocity,
  double _minX,
  double _maxX,
)
```

使用给定的参数创建一个 [BoundedFrictionSimulation]，参数分别为：流体阻力系数 _cₓ_（一个无单位的值）；初始位置 _x₀_（与 [x] 所用的长度单位相同）；初始速度 _dx₀_（与 [dx] 所用的速度单位相同）；位置的最小值；以及位置的最大值。最小值和最大值必须与初始位置使用相同的单位，且初始位置必须在给定的范围之内。
