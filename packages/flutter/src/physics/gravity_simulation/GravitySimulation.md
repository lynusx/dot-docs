---
title: GravitySimulation
slug: GravitySimulation-class
---

一个施加恒定加速力的模拟。

对遵循牛顿第二运动定律的粒子进行建模。当位置超过设定的阈值时，模拟结束。

{@tool snippet}

此方法触发一个 [AnimationController]（一个先前构造好的 `_controller` 字段），以模拟下落 300 像素的过程。

```dart
void _startFall() {
  _controller.animateWith(GravitySimulation(
    10.0, // acceleration, pixels per second per second
    0.0, // starting position, pixels
    300.0, // ending position, pixels
    0.0, // starting velocity, pixels per second
  ));
}
```

{@end-tool}

此 [AnimationController] 可与 [AnimatedBuilder] 配合使用，为子组件的位置添加动画，使其看起来像在下落。

结束距离阈值（构造函数的第三个参数）必须指定为正数，但可以在正方向或负方向上到达。例如（假设负数代表比正数更高的物理位置，正如常规 [Canvas] 坐标系统中的情况），如果加速度为正（"向下"），起始速度为负（"向上"），且起始距离为零，那么粒子会先从原点上升，到达一个平台期，然后回落并越过原点。如果结束距离阈值小于该平台的高度，模拟会在上升过程中结束；否则，模拟会在下落过程中结束，即粒子经过原点下方达到该距离之后。

另请参阅：

- [Curves.bounceOut]，一个 [Curve]，具有相似的美感，但包含弹跳效果。

## 构造函数

### new

```dart
GravitySimulation(
  double acceleration,
  double distance,
  double endDistance,
  double velocity,
)
```

使用给定的参数创建一个 [GravitySimulation]，这些参数依次为：持续施加的加速度；相对于原点的初始位置；从原点出发（在任一方向上）超过该距离即视为模拟"完成"的距离大小，该值必须为正数；以及初始速度。

初始位置和最大距离以任意长度单位 L（相对于任意原点）来度量。该单位与 [x] 所用的单位一致。

用于 [x]、[dx] 和 [isDone] 参数的时间单位 T，结合前述的长度单位，共同决定了速度和加速度参数必须使用的单位：分别为 L/T 和 L/T²。从 [dx] 得到的速度也使用相同的速度单位。
