---
title: LinearGradient
slug: LinearGradient-class
---

一个二维线性渐变。

{@youtube 560 315 https://www.youtube.com/watch?v=gYNTcgZVcWw}

此类由 [BoxDecoration] 用于表示线性渐变，对 `dart:ui` 库中 [ui.Gradient.linear] 构造函数的参数进行了抽象封装。

一个渐变有两个锚点：[begin] 和 [end]。[begin] 点对应 0.0，[end] 点对应 1.0。这些点以分数形式表示，因此同一个渐变可以在不同尺寸的盒子上复用，而无需修改参数。（这与 [ui.Gradient.linear] 不同，后者的参数以逻辑像素表示。）

[colors] 由一个 [Color] 对象列表描述，其中必须至少包含两种颜色。如果指定了 [stops] 列表，其长度必须与 [colors] 相同，它以 0.0 到 1.0 之间的分数表示每种颜色在起点到终点向量上的位置。如果为 null，则假定为均匀分布。

[begin] 之前和 [end] 之后的画布区域会按 [tileMode] 进行着色。

通常此类会与负责绘制的 [BoxDecoration] 搭配使用。若要直接使用 [LinearGradient] 在画布上绘制，请参阅 [createShader]。

{@tool dartpad}
此示例通过让 [Container] 显示一个带有 [LinearGradient] 的 [BoxDecoration]，绘制出一幅颜色渐变扫过的图案。

**代码见 examples/api/lib/painting/gradient/linear_gradient.0.dart**
{@end-tool}

另请参阅：

- [RadialGradient]，以同心圆的形式呈现渐变，并附有一个展示 [Gradient] 对象另一种用法的示例。
- [SweepGradient]，以围绕中心点扫过的弧形呈现渐变。
- [BoxDecoration]，可以在其 [BoxDecoration.gradient] 属性中使用 [LinearGradient]。

## 构造函数

### new

```dart
const LinearGradient({
  AlignmentGeometry begin = Alignment.centerLeft,
  AlignmentGeometry end = Alignment.centerRight,
  required List<Color> colors,
  List<double>? stops,
  TileMode tileMode = TileMode.clamp,
  GradientTransform? transform,
})
```

创建一个线性渐变。

如果 [stops] 不为 null，其长度必须与 [colors] 相同。

## 静态方法

### lerp

```dart
LinearGradient? lerp(LinearGradient? a, LinearGradient? b, double t)
```

在两个 [LinearGradient] 之间进行线性插值。

如果其中一个渐变为 null，此函数会从一个（使用 [scale]）在 [begin]、[end]、[stops] 和 [tileMode] 上与另一个渐变匹配、[colors] 相同但完全透明的渐变开始插值。

如果两个渐变都不为 null，它们的 [colors] 数量必须相同。

`t` 参数表示在时间线上的位置：0.0 表示插值尚未开始，返回 `a`（或与 `a` 等效的值）；1.0 表示插值已完成，返回 `b`（或与 `b` 等效的值）；介于两者之间的值表示插值处于 `a` 与 `b` 之间时间线上的相应位置。插值可以外推到 0.0 和 1.0 之外，因此负值和大于 1.0 的值也是合法的（例如 [Curves.elasticInOut] 这类曲线就很容易生成这样的值）。

`t` 的取值通常来自 [Animation<double>]，例如 [AnimationController]。

## 实例属性

### begin

渐变 stop 0.0 所在的位置偏移。

如果它是一个 [Alignment]，则以从坐标 (0.0, 0.0) 出发的向量表示，该坐标空间将绘制盒的中心映射为 (0.0, 0.0)，右下角映射为 (1.0, 1.0)。

例如，起始偏移 (-1.0, 0.0) 位于盒子左边缘的中点处。

它也可以是一个 [AlignmentDirectional]，其中 start 在从左到右的语境中对应左侧，在从右到左的语境中对应右侧。如果此处提供了依赖文本方向的值，则调用 [createShader] 方法时必须提供 [TextDirection]。

### end

渐变 stop 1.0 所在的位置偏移。

如果它是一个 [Alignment]，则以从坐标 (0.0, 0.0) 出发的向量表示，该坐标空间将绘制盒的中心映射为 (0.0, 0.0)，右下角映射为 (1.0, 1.0)。

例如，起始偏移 (1.0, 0.0) 位于盒子右边缘的中点处。

它也可以是一个 [AlignmentDirectional]，其中 start 在从左到右的语境中对应左侧，在从右到左的语境中对应右侧。如果此处提供了依赖文本方向的值，则调用 [createShader] 方法时必须提供 [TextDirection]。

### tileMode

此渐变在 [begin] 之前和 [end] 之后的区域应如何平铺该平面。

详情参阅 [TileMode]。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_clamp_linear.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_decal_linear.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_mirror_linear.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_repeated_linear.png)

## 实例方法

### scale

```dart
LinearGradient scale(double factor)
```

override
返回一个新的 [LinearGradient]，其颜色按给定因子缩放。

由于被缩放的是 Color 的 alpha 分量，因子为 0.0 或更小时，得到的渐变将完全透明。
</content>
