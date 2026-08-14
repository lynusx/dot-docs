---
title: CatmullRomSpline
slug: CatmullRomSpline-class
---

一个 2D 样条曲线，使用向心 Catmull-Rom 样条平滑地经过给定的控制点。

使用 [transform] 对该曲线求值时，输出值会从一个控制点平滑过渡到下一个控制点，并依次经过这些控制点。

{@template flutter.animation.CatmullRomSpline}
与大多数三次样条曲线不同，Catmull-Rom 样条曲线的优势在于其曲线会经过给定的控制点。它们是三次多项式表示形式，事实上，Catmull-Rom 样条曲线在数学上可以转换为三次样条曲线。此类实现了一种"向心"（centripetal）Catmull-Rom 样条曲线。"向心"一词意味着它不会在单个线段内形成循环或自相交。
{@endtemplate}

另请参阅：
- 维基百科上的 [Centripetal Catmull–Rom splines](https://en.wikipedia.org/wiki/Centripetal_Catmull%E2%80%93Rom_spline)（向心 Catmull-Rom 样条曲线）。
- [Parameterization and Applications of Catmull-Rom Curves](http://faculty.cs.tamu.edu/schaefer/research/cr_cad.pdf)，一篇关于使用 Catmull-Rom 样条曲线的论文。
- [CatmullRomCurve]，一种以 [CatmullRomSpline] 作为内部表示形式的动画曲线。

## 构造函数

### new

```dart
CatmullRomSpline(
  List<Offset> controlPoints, {
  double tension = 0.0,
  Offset? startHandle,
  Offset? endHandle,
})
```

构造一条向心 Catmull-Rom 样条曲线。

`controlPoints` 参数是一个包含 4 个或更多点的列表，用于描述该曲线必须经过的点。

可选参数 `tension` 控制曲线逼近给定 `controlPoints` 的紧密程度，取值范围为 0.0 到 1.0（闭区间）。默认值为 0.0，可提供最平滑的曲线；取值为 1.0 时，则在各点之间产生线性插值。

可选的 `endHandle` 和 `startHandle` 分别是起始和终止的控制手柄位置。如果未指定，它们会分别通过延伸 `controlPoints` 中第一条和/或最后一条线段所构成的直线自动生成。样条曲线不会经过这些手柄点，但它们会影响样条曲线起点和终点处的斜率。样条曲线会尝试匹配起始手柄或终止手柄与相邻的第一个或最后一个控制点所构成直线的斜率。默认值的选取原则是：让两端的斜率与控制点中第一条或最后一条线段的斜率相匹配。

`controlPoints` 列表必须至少包含 4 个控制点才能进行插值。

内部曲线数据结构会在首次调用 [transform] 时惰性计算。如果希望预先计算这些结构，请改用 [CatmullRomSpline.precompute]。

### precompute

```dart
CatmullRomSpline.precompute(
  List<Offset> controlPoints, {
  double tension = 0.0,
  Offset? startHandle,
  Offset? endHandle,
})
```

构造一条向心 Catmull-Rom 样条曲线。

与 [CatmullRomSpline.new] 相同，区别在于内部数据结构是预先计算的，而不是惰性计算的。

