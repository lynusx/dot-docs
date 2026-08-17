---
title: Split
slug: Split-class
---

一条曲线，在 [split] 之前按 [beginCurve] 变化，之后按 [endCurve] 变化。

Split 曲线适用于这样的场景：组件必须跟随用户手指移动（这需要线性动画），但在手指抬起后又可以按指定曲线（通过 [endCurve] 参数指定）做出抛掷效果。在这种情况下，[split] 的值就是手指抬起那一刻动画的进度。

例如，若 [split] 设为 0.5，[beginCurve] 为 [Curves.linear]，[endCurve] 为 [Curves.easeOutCubic]，那么曲线左下四分之一段将是一条直线，右上四分之一段则会包含完整的 [Curves.easeOutCubic] 曲线。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_split.mp4}

## 构造函数

### new

```dart
const Split(
  double split, {
  Curve beginCurve = Curves.linear,
  Curve endCurve = Curves.easeOutCubic,
})
```

创建一条分段曲线。

## 实例属性

### beginCurve

到达 [split] 之前使用的曲线。

默认为 [Curves.linear]。

### endCurve

到达 [split] 之后使用的曲线。

默认为 [Curves.easeOutCubic]。

### split

用于划分 [beginCurve] 和 [endCurve] 的进度值。

在此值之前，曲线按 [beginCurve] 变化；在此值之后，曲线按 [endCurve] 变化。

当 t 恰好等于 `split` 时，曲线的值为 `split`。

必须介于 0 和 1.0 之间（包含两端）。
