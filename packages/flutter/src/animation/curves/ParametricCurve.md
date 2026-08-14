---
title: ParametricCurve
slug: ParametricCurve-class
---

一个抽象类，提供了求值参数曲线的接口。

参数曲线会将沿曲线的参数（因此得名）`t` 转换为该 `t` 值处曲线的取值。曲线可以是任意维度的，但通常是一维、二维或三维曲线。

另请参阅：

- [Curve]，一条从 0.0 开始、到 1.0 结束的一维动画缓动曲线。
- [Curve2D]，一条将参数转换为二维点的参数曲线。

## 构造函数

### new

```dart
const ParametricCurve()
```

抽象的 const 构造函数，使子类得以提供 const 构造函数，从而可用于 const 表达式中。

## 实例方法

### transform

```dart
T transform(double t)
```

返回曲线在 `t` 点处的取值。

此方法会先断言 t 的值介于 0 和 1 之间，然后再委托给 [transformInternal]。

建议子类重写 [transformInternal] 而非此方法，因为上述边界检查已经在 [transform] 的默认实现中处理好了，[transform] 会把其余逻辑委托给 [transformInternal]。

### transformInternal

```dart
T transformInternal(double t)
```

返回曲线在 `t` 点处的取值。

给定的参数值 `t` 会介于 0.0 和 1.0 之间（包含两端）。

