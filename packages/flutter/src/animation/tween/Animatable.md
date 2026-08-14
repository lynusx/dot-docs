---
title: Animatable
slug: Animatable-class
---

一个对象，在给定 [Animation<double>] 作为输入时，可以生成类型为 [T] 的值。

输入动画的值通常在 0.0 到 1.0 的范围内。不过原则上，也可以提供任意值。

[Animatable] 的主要子类是 [Tween]。

## 构造函数

### new

```dart
const Animatable()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可以在 const 表达式中使用。

### fromCallback

```dart
const Animatable.fromCallback(AnimatableCallback<T> callback)
```

根据提供的 [callback] 创建一个新的 [Animatable]。

另请参阅：

- [Animation.drive]，其中提供了如何使用此方法的示例。

## 实例方法

### animate

```dart
Animation<T> animate(Animation<double> parent)
```

返回一个新的 [Animation]，它由给定的动画驱动，但取值由此对象决定。

本质上，这会返回一个 [Animation]，它会自动将 [evaluate] 方法应用于父动画的值。

另请参阅：

- [AnimationController.drive]，它从相反的起点做了同样的事。

### chain

```dart
Animatable<T> chain(Animatable<double> parent)
```

返回一个新的 [Animatable]，其值先对给定的父对象求值，再用求得的结果对此对象求值来确定。

此方法表示在 [transform] 上的函数组合：返回的 [Animatable] 的 [transform] 方法，是将此对象的 [transform] 方法与给定父对象的 [transform] 方法组合的结果。

这使得 [Tween] 可以在获取 [Animation] 之前先进行链式调用，而不必为中间结果分配 [Animation]。

### evaluate

```dart
T evaluate(Animation<double> animation)
```

此对象在给定 [Animation] 下的当前值。

此函数通过委托给 [transform] 来实现。想要提供自定义行为的子类应重写 [transform]，而不是 [evaluate]。

另请参阅：

- [transform]，与此类似，但直接接受一个 `t` 值，而不是 [Animation]。
- [animate]，它通过持续应用 [evaluate] 来根据此对象创建一个 [Animation]。

### transform

```dart
T transform(double t)
```

返回该对象在点 `t` 处的值。

`t` 的值名义上是 0.0 到 1.0 范围内的一个分数，但实际上可能超出此范围。

另请参阅：

- [evaluate]，它是将 [transform] 应用于 [Animation] 的值的简写形式。
- [Curve.transform]，一个用于缓动曲线的类似方法。
