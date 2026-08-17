---
title: CatmullRomCurve
slug: CatmullRomCurve-class
---

一种动画缓动曲线，使用向心 Catmull-Rom 样条平滑地经过给定的控制点。

使用 [transform] 对该曲线求值时，曲线值会从 (0.0, 0.0) 开始，平滑地插值经过各个给定点，最后到达 (1.0, 1.0)。

{@macro flutter.animation.CatmullRomSpline}

此类使用向心 Catmull-Rom 曲线（一个 [CatmullRomSpline]）作为其内部表示形式。"向心"一词意味着它不会在单个线段内形成循环或自相交，对应的 Catmull-Rom α（alpha）值为 0.5。

另请参阅：

- [CatmullRomSpline]，此曲线用于生成其取值的 2D 样条曲线。
- 维基百科上关于 [向心 Catmull-Rom 样条曲线](https://en.wikipedia.org/wiki/Centripetal_Catmull%E2%80%93Rom_spline) 的文章。
- [CatmullRomCurve.new]，其中描述了对输入控制点的约束条件。
- 这篇 [关于使用 Catmull-Rom 样条曲线的论文](http://faculty.cs.tamu.edu/schaefer/research/cr_cad.pdf)。

## 构造函数

### new

```dart
CatmullRomCurve(List<Offset> controlPoints, {double tension = 0.0})
```

构造一条向心 [CatmullRomCurve]。

它接受一个包含 2 个或更多点的列表，用于描述该曲线必须经过的点。有关控制点的限制条件说明，请参阅 [controlPoints]。除了给定的 [controlPoints] 之外，曲线还会以 (0.0, 0.0) 处的一个隐式控制点作为起点，并以 (1.0, 1.0) 处的一个隐式控制点作为终点，从而使曲线在这两点开始和结束。

可选参数 [tension] 控制曲线逼近给定 `controlPoints` 的紧密程度，取值范围为 0.0 到 1.0（闭区间）。默认值为 0.0，可提供最平滑的曲线；取值为 1.0 时，等价于在各点之间进行线性插值。

内部曲线数据结构会在首次调用 [transform] 时惰性计算。如果希望预先计算该曲线，请改用 [CatmullRomCurve.precompute]。

另请参阅：

- 这篇 [关于使用 Catmull-Rom 样条曲线的论文](http://faculty.cs.tamu.edu/schaefer/research/cr_cad.pdf)。

### precompute

```dart
CatmullRomCurve.precompute(
  List<Offset> controlPoints, {
  double tension = 0.0,
})
```

构造一条向心 [CatmullRomCurve]。

与 [CatmullRomCurve.new] 相同，但它会预先计算内部曲线数据结构，从而使计算负载更加可预测。

## 静态方法

### validateControlPoints

```dart
bool validateControlPoints(
  List<Offset>? controlPoints, {
  double tension = 0.0,
  List<String>? reasons,
})
```

验证给定的一组 [CatmullRomCurve] 控制点是否格式正确，并且不会生成自相交的样条曲线。

调试模式下，该方法还用于验证曲线，以确保它不会违反 [CatmullRomCurve.new] 构造函数的约定。

在调试模式下，如果 `reasons` 非空，此函数会用遇到的问题描述填充 `reasons`。在发布模式下，`reasons` 参数会被忽略。

在发布模式下，该函数可用于判断对曲线提出的修改是否会产生一条有效的曲线。

## 实例属性

### controlPoints

用于创建此曲线的控制点。

[controlPoints] 中每个 [Offset] 的 `dx` 值代表曲线应经过同一控制点 `dy` 值时所对应的动画取值。

[controlPoints] 列表必须满足以下条件：

- 该列表必须至少包含 2 个点。
- 每个点的 X 值必须大于 0.0 且小于 1.0。
- 每个点的 X 值必须大于前一个点的 X 值（即单调递增）。Y 值不受约束。
- 生成的样条曲线在 X 方向上必须是单值的。也就是说，每个 X 值必须恰好对应一个 Y 值。这意味着这些控制点不能生成自我循环或重叠的样条曲线。

可以使用静态函数 [validateControlPoints] 来检查是否满足这些条件，满足时会返回 true。在调试模式下，它还可以选择以文本形式返回问题原因列表。在调试模式下，构造函数会断言这些条件均已满足，并在断言触发时打印出原因。

使用 [transform] 对该曲线求值时，曲线值会从一个控制点平滑插值到下一个控制点，依次经过 (0.0, 0.0)、给定的控制点，最后到达 (1.0, 1.0)。

### tension

曲线的"张力"（tension）。

[tension] 属性控制曲线逼近给定 [controlPoints] 的紧密程度，取值范围为 0.0 到 1.0（闭区间）。此属性可选，默认值为 0.0，可提供最平滑的曲线；取值为 1.0 时，等价于在各控制点之间进行线性插值。
