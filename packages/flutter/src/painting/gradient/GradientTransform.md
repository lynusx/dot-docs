---
title: GradientTransform
slug: GradientTransform-class
---

用于变换渐变 shader 的基类，变换只作用于渐变本身，而不会应用到整个画布。

例如，[SweepGradient] 通常从 3 点钟方向开始渐变并顺时针绘制。若要让渐变看起来从 6 点钟方向开始，可以提供一个角度为 `pi/4` 弧度（即 45 度）的 [GradientRotation]。

## 构造函数

### new

```dart
const GradientTransform()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可在 const 表达式中使用。

## 实例方法

### transform

```dart
Matrix4? transform(Rect bounds, {TextDirection? textDirection})
```

当 [Gradient] 创建其 [Shader] 时，会调用此方法来确定针对给定的 [Rect] 和 [TextDirection]，应对该 shader 应用怎样的变换。

实现者可以从此方法返回 null，其最终效果与返回 [Matrix4.identity] 相同。
</content>
