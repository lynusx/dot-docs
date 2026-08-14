---
title: ClampedSimulation
slug: ClampedSimulation-class
---

一个对另一个模拟施加限制的模拟。

这些限制仅应用于另一个模拟的输出。例如，如果对一个重力模拟施加最大位置限制，且粒子的初始速度向上、加速度向下，最大位置介于初始位置和曲线顶点之间，那么粒子返回初始位置所需的时间，会与未施加该最大值限制时相同；唯一的区别是，在原本会被报告为更高的那些时刻，位置会被报告为被固定在最大值处。

同样地，这也意味着当 [x] 或 [dx] 其中一个被限制时，[x] 的变化速率将与报告的 [dx] 值不一致。

限制不会影响 [isDone] 的逻辑，它反映的仍是底层模拟本身的逻辑。

## 构造函数

### new

```dart
ClampedSimulation(
  Simulation simulation, {
  double xMin = double.negativeInfinity,
  double xMax = double.infinity,
  double dxMin = double.negativeInfinity,
  double dxMax = double.infinity,
})
```

创建一个 [ClampedSimulation]，用于限制给定的模拟。

具名参数指定了应用于 [x] 和 [dx] 的限制行为的范围。

## 实例属性

### dxMax

应用于 [dx] 的最大值。

### dxMin

应用于 [dx] 的最小值。

### simulation

被限制的模拟。对 [x]、[dx] 和 [isDone] 的调用会被转发给该模拟。

### xMax

应用于 [x] 的最大值。

### xMin

应用于 [x] 的最小值。
