---
title: Tween
slug: Tween-class
---

起始值和结束值之间的线性插值。

如果你想要在一个范围内进行插值，[Tween] 会很有用。

要将 [Tween] 对象用于动画，请调用该 [Tween] 对象的 [animate] 方法，并向其传入你想要修改的 [Animation] 对象。

你可以使用 [chain] 方法将多个 [Tween] 对象链接在一起，得到它们各自 [transform] 方法的函数组合。对得到的 [Tween] 调用 [animate] 来配置单个 [Animation] 对象，与依次分别在每个 [Tween] 上调用 [animate] 方法产生的结果相同，但效率更高，因为它避免了为中间结果创建 [Animation] 对象。

{@tool snippet}

假设 `_controller` 是一个 [AnimationController]，我们想创建一个由该控制器控制的 [Animation<Offset>]，并将其保存到 `_animation` 中。下面是两种可能的实现方式：

```dart
_animation = _controller.drive(
  Tween<Offset>(
    begin: const Offset(100.0, 50.0),
    end: const Offset(200.0, 300.0),
  ),
);
```

{@end-tool}
{@tool snippet}

```dart
_animation = Tween<Offset>(
  begin: const Offset(100.0, 50.0),
  end: const Offset(200.0, 300.0),
).animate(_controller);
```

{@end-tool}

在这两种情况下，`_animation` 变量都持有一个对象：在 `_controller` 动画的生命周期内，该对象返回的值（`_animation.value`）描绘出上面两个偏移量之间连线上的一个点。如果在上面的代码中使用 [MaterialPointArcTween] 而不是 [Tween<Offset>]，这些点将沿着一条优美的曲线移动，而不是直线，且无需做其他任何改动。

## 性能优化

补间动画（Tween）是可变的：具体来说，它们的 [begin] 和 [end] 值可以在运行时更改。使用 [Tween] 通过 [Animation.drive] 创建的对象，会立即响应底层 [Tween] 的变化（不过只有当 [Animation] 正在活跃地播放动画时，才会触发监听器）。这可以用来动态更改动画，而不必重新创建从 [AnimationController] 到最终 [Tween] 这条链上的所有对象。

不过，如果一个 [Tween] 的值永不改变，还可以应用进一步的优化：将该对象存储在一个 `static final` 变量中，这样每次需要该 [Tween] 时都会使用完全相同的实例。例如，这比每次调用 [State.build] 方法时都重新创建一个相同的 [Tween] 更可取。

## 需要特殊考虑的类型

拥有 [lerp] 静态方法的类，通常都有对应的专用 [Tween] 子类来调用该方法。例如，[ColorTween] 使用 [Color.lerp] 来实现 [ColorTween.lerp] 方法。

定义了用于组合值的 `+` 和 `-` 运算符（`T + T → T` 和 `T - T → T`），以及用于通过与 double 相乘来缩放的 `*` 运算符（`T * double → T`）的类型，可以直接与 `Tween<T>` 一起使用。

但这并不适用于所有拥有 `+`、`-` 和 `*` 运算符的类型。特别是 [int] 并不满足这一精确的约定（`int * double` 实际上返回的是 [num]，而不是 [int]）。因此，有两个专门的类可以用来对整数进行插值：

- [IntTween]，它是线性插值的一种近似（使用 [double.round]）。
- [StepTween]，它使用 [double.floor]，确保结果永远不会大于使用 `Tween<double>` 时得到的结果。

[Size] 上的相关运算符同样不满足这一约定，因此 [SizeTween] 使用 [Size.lerp]。

此外，一些*确实*拥有合适的 `+`、`-` 和 `*` 运算符的类型，仍然有专用的 [Tween] 子类，以更特殊化的方式执行插值。上文提到的 [MaterialPointArcTween] 就是其中一个例子。[AlignmentTween]、[AlignmentGeometryTween] 和 [FractionalOffsetTween] 是另一组 [Tween]s，它们使用专用的 `lerp` 方法，而不是仅仅依赖运算符（这尤其能让它们以更实用的方式处理 null 值）。

## 可空性

[begin] 和 [end] 字段是可空的；[Tween] 在创建时不必指定非空值。

如果 `T` 是可空的，那么 [lerp] 和 [transform] 可能返回 null。这种情况通常出现在 [begin] 为 null 且 `t` 为 0.0，或 [end] 为 null 且 `t` 为 1.0，又或者两者都为 null（此时 `t` 可以取任意值）的情况下。

如果 `T` 是非空的，那么在使用 [lerp] 或 [transform] 之前，[begin] 和 [end] 必须都设置为非空值，否则会抛出异常。

## 实现补间动画

要针对新类型对此类进行特化，子类应实现 [lerp] 方法（以及一个构造函数）。此类的其他方法都是基于 [lerp] 定义的。

## 构造函数

### new

```dart
Tween({T? begin, T? end})
```

创建一个补间动画。

在此补间动画首次使用之前，[begin] 和 [end] 属性必须为非空值，但如果这些值稍后再填充，构造函数的参数可以为 null。

## 实例属性

### begin

此变量在动画开始时的值。

有关此属性是否可以为 null 的详细信息（因子类而异），请参阅构造函数。

### end

此变量在动画结束时的值。

有关此属性是否可以为 null 的详细信息（因子类而异），请参阅构造函数。

## 实例方法

### lerp

```dart
T lerp(double t)
```

返回此变量在给定动画时钟值下的值。

此方法的默认实现使用 `T` 上的 `+`、`-` 和 `*` 运算符。因此，调用此方法时 [begin] 和 [end] 属性必须为非空。

不过一般来说，此方法是可能返回 null 的，尤其是当 `t`=0.0 且 [begin] 为 null，或 `t`=1.0 且 [end] 为 null 时。

### transform

```dart
T transform(double t)
```

重写
返回给定动画的当前值对应的插值结果。

当动画的值分别为 0.0 或 1.0 时，此方法返回 `begin` 和 `end`。

此函数通过委托给 [lerp] 来实现。想要提供自定义行为的子类应重写 [lerp]，而不是 [transform]（也不是 [evaluate]）。

有关调用此方法时 [begin] 和 [end] 属性是否可以为 null 的详细信息（因子类而异），请参阅构造函数。
