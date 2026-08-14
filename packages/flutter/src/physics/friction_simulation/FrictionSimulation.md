---
title: FrictionSimulation
slug: FrictionSimulation-class
---

一个施加阻力以减慢粒子速度的模拟。

对受流体阻力（例如空气阻力）影响的粒子进行建模。

当粒子的速度降至零（处于当前速度 [tolerance] 之内）时，模拟结束。

## 构造函数

### new

```dart
FrictionSimulation(
  double drag,
  double position,
  double velocity, {
  Tolerance tolerance,
  double constantDeceleration = 0,
})
```

使用给定的参数创建一个 [FrictionSimulation]，参数分别为：流体阻力系数 _cₓ_（一个无单位的值）；初始位置 _x₀_（与 [x] 所用的长度单位相同）；以及初始速度 _dx₀_（与 [dx] 所用的速度单位相同）。

### through

```dart
FrictionSimulation.through(
  double startPosition,
  double endPosition,
  double startVelocity,
  double endVelocity,
)
```

创建一个新的摩擦力模拟，其流体阻力系数（_cₓ_）会被设定为确保模拟在指定的起始和结束位置、速度之间进行。

位置必须使用与 [x] 相同的单位，速度必须使用与 [dx] 相同的单位。

起始速度和结束速度的符号必须相同，起始速度的大小必须大于结束速度的大小，并且速度方向必须与粒子从起始位置到达结束位置的方向一致。

## 实例属性

### finalX

no setter
[x] 在 `double.infinity` 处的值。

## 实例方法

### timeAtX

```dart
double timeAtX(double x)
```

`x(time)` 的值等于 [x] 时所对应的时间。

如果模拟永远不会到达 [x]，则返回 `double.infinity`。
