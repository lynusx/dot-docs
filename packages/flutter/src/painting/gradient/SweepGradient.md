---
title: SweepGradient
slug: SweepGradient-class
---

二维扫描渐变。

[BoxDecoration] 使用此类表示扫描渐变。此类对 `dart:ui` 库中 [ui.Gradient.sweep] 构造函数的参数进行了抽象封装。

渐变具有 [center]、[startAngle] 和 [endAngle]。[startAngle] 对应 0.0，[endAngle] 对应 1.0。这些角度以弧度表示。

[colors] 由一个 [Color] 对象列表描述，至少需要两种颜色。如果指定了 [stops] 列表，其长度必须与 [colors] 相同，用于指定每种颜色在起点到终点向量上的位置比例（介于 0.0 到 1.0 之间）。如果为 null，则假定颜色均匀分布。

画布上 [startAngle] 之前和 [endAngle] 之后的区域，将根据 [tileMode] 进行着色。

通常此类与 [BoxDecoration] 搭配使用，由后者完成绘制。若要直接使用 [SweepGradient] 在画布上绘制，请参阅 [createShader]。

{@tool snippet}

此示例在每个象限绘制不同的颜色。

```dart
Container(
  decoration: const BoxDecoration(
    gradient: SweepGradient(
      center: FractionalOffset.center,
      colors: <Color>[
        Color(0xFF4285F4), // 蓝色
        Color(0xFF34A853), // 绿色
        Color(0xFFFBBC05), // 黄色
        Color(0xFFEA4335), // 红色
        Color(0xFF4285F4), // 再次使用蓝色，以便与起点无缝衔接
      ],
      stops: <double>[0.0, 0.25, 0.5, 0.75, 1.0],
    ),
  )
)
```

{@end-tool}

{@tool snippet}

此示例在上面渐变的基础上，将其旋转 `math.pi/4` 弧度，即 45 度。

```dart
Container(
  decoration: const BoxDecoration(
    gradient: SweepGradient(
      center: FractionalOffset.center,
      colors: <Color>[
        Color(0xFF4285F4), // 蓝色
        Color(0xFF34A853), // 绿色
        Color(0xFFFBBC05), // 黄色
        Color(0xFFEA4335), // 红色
        Color(0xFF4285F4), // 再次使用蓝色，以便与起点无缝衔接
      ],
      stops: <double>[0.0, 0.25, 0.5, 0.75, 1.0],
      transform: GradientRotation(math.pi/4),
    ),
  ),
)
```

{@end-tool}

另请参阅：

- [LinearGradient]，以平行线方式呈现渐变，其中的示例展示了使用 [Gradient] 对象的另一种方式。
- [RadialGradient]，以同心圆方式呈现渐变，其中的示例展示了使用 [Gradient] 对象的另一种方式。
- [BoxDecoration]，可在其 [BoxDecoration.gradient] 属性中使用 [SweepGradient]。

## 构造函数

### new

```dart
const SweepGradient({
  AlignmentGeometry center = Alignment.center,
  double startAngle = 0.0,
  double endAngle = math.pi * 2,
  required List<Color> colors,
  List<double>? stops,
  TileMode tileMode = TileMode.clamp,
  GradientTransform? transform,
})
```

创建一个扫描渐变。

如果 [stops] 不为 null，其长度必须与 [colors] 相同。

## 静态方法

### lerp

```dart
SweepGradient? lerp(SweepGradient? a, SweepGradient? b, double t)
```

在两个 [SweepGradient] 之间进行线性插值。

如果其中一个渐变为 null，则返回非 null 的渐变，并按照 [scale] 函数相同的方式对其颜色进行缩放。

如果两个渐变都不为 null，则它们必须具有相同数量的 [colors]。

`t` 参数表示时间线上的位置：0.0 表示插值尚未开始，返回 `a`（或与 `a` 等效的值）；1.0 表示插值已经完成，返回 `b`（或与 `b` 等效的值）；介于两者之间的值，表示插值处于 `a` 与 `b` 之间时间线上的相应位置。插值可以外推到 0.0 和 1.0 范围之外，因此负值和大于 1.0 的值同样有效（这类值可以很容易地由 [Curves.elasticInOut] 等曲线生成）。

`t` 的取值通常来自 [Animation<double>]，例如 [AnimationController]。

## 实例属性

### center

渐变的中心，表示为 (-1.0, -1.0) x (1.0, 1.0) 正方形内的一个偏移量，该正方形描述的渐变会被映射到绘制框上。

例如，对齐方式为 (0.0, 0.0) 会将扫描渐变放置在绘制框的中心。

如果此值为 [Alignment]，则表示为从坐标 (0.0, 0.0) 出发的向量，该坐标空间将绘制框的中心映射为 (0.0, 0.0)，右下角映射为 (1.0, 1.0)。

此值也可以是 [AlignmentDirectional]，其中"起始端"在从左到右的语境中为左侧，在从右到左的语境中为右侧。如果此处提供了依赖文本方向的值，则调用 [createShader] 方法时需要提供 [TextDirection]。

### endAngle

渐变中位置 1.0 所在的角度，以弧度表示。

该角度从 x 轴正方向开始，按顺时针方向以弧度计量。

超出 `[0, 2π]` 范围的值会通过取模运算归一化为该范围内的等效角度。

渐变会在 [startAngle] 与 [endAngle] 之间的扇形区域内绘制，该扇形区域之外的行为由 [tileMode] 决定。

默认值为 math.pi * 2（2π，即一个完整的圆）。

### startAngle

渐变中位置 0.0 所在的角度，以弧度表示。

该角度从 x 轴正方向开始，按顺时针方向以弧度计量。

超出 `[0, 2π]` 范围的值会通过取模运算归一化为该范围内的等效角度。

渐变会在 [startAngle] 与 [endAngle] 之间的扇形区域内绘制，该扇形区域之外的行为由 [tileMode] 决定。

默认值为 0.0。

### tileMode

此渐变在 [startAngle] 之前和 [endAngle] 之后的区域中应如何平铺该平面。

渐变会在 [startAngle] 与 [endAngle] 之间的扇形区域内绘制，[tileMode] 决定剩余区域的表现方式：

- [TileMode.clamp]：边缘颜色延伸填充剩余区域。
- [TileMode.repeated]：渐变沿角度方向重复。
- [TileMode.mirror]：渐变沿角度方向镜像。
- [TileMode.decal]：仅绘制渐变，剩余区域保持透明。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_clamp_sweep.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_decal_sweep.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_mirror_sweep.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_repeated_sweep.png)

## 实例方法

### scale

```dart
SweepGradient scale(double factor)
```

override
返回一个新的 [SweepGradient]，其颜色按给定的系数进行缩放。

由于被缩放的是 Color 的透明度（alpha）分量，系数小于或等于 0.0 时会得到完全透明的渐变。
