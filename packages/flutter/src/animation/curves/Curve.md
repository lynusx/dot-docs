---
title: Curve
slug: Curve-class
---

一种参数化的动画缓动曲线，即把单位区间映射到单位区间的一种映射关系。

缓动曲线用于随时间调整动画的变化速率，使动画可以加速和减速，而不是以恒定速率移动。

[Curve] 必须将 t=0.0 映射到 0.0，将 t=1.0 映射到 1.0。

另请参阅：

- [Curves]，常见动画缓动曲线的集合。
- [CurveTween]，可用于将 [Curve] 应用到 [Animation] 上。
- [Canvas.drawArc]，用于绘制圆弧，与缓动曲线无关。
- [Animatable]，一个更灵活的接口，可将分数值映射到任意值。

## 构造函数

### new

```dart
const Curve()
```

抽象的 const 构造函数，使子类能够提供 const 构造函数，从而可在 const 表达式中使用。

## 实例属性

### flipped

无设置器
返回一条新曲线，它是此曲线反转后的倒序版本。

这在配合 [CurvedAnimation.reverseCurve] 使用时通常很有用。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_bounce_in.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_flipped.mp4}

另请参阅：

- [FlippedCurve]，用于实现此 getter 的类。
- [ReverseAnimation]，它反转的是 [Animation] 而不是 [Curve]。
- [CurvedAnimation]，可分别指定曲线和反向曲线。

## 实例方法

### transform

```dart
double transform(double t)
```

重写
返回该曲线在点 `t` 处的值。

此函数必须确保以下几点：

- `t` 的值必须在 0.0 到 1.0 之间
- `t`=0.0 和 `t`=1.0 的值必须分别映射到 0.0 和 1.0。

建议子类重写 [transformInternal] 而不是此函数，因为上述情况已经在 [transform] 的默认实现中处理好了，该默认实现会将剩余逻辑委托给 [transformInternal]。
