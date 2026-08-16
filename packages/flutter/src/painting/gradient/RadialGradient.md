---
title: RadialGradient
slug: RadialGradient-class
---

一个二维放射状渐变。

此类由 [BoxDecoration] 用于表示放射状渐变，对 `dart:ui` 库中 [ui.Gradient.radial] 构造函数的参数进行了抽象封装。

一个普通的放射状渐变有一个 [center] 和一个 [radius]。[center] 点对应 0.0，以 [center] 为圆心、半径为 [radius] 的圆环对应 1.0。这些长度以分数形式表示，因此同一个渐变可以在不同尺寸的盒子上复用，而无需修改参数。（这与 [ui.Gradient.radial] 不同，后者的参数以逻辑像素表示。）

此外还可以创建一种双点（或称聚焦点）放射状渐变（有时也称为双点圆锥渐变，但它与对应 [SweepGradient] 的 CSS conic 渐变不是同一回事）。可以像指定 [center] 和 [radius] 那样指定 [focal] 点和 [focalRadius]，这会使渲染出的渐变看起来指向或朝着 [focal] 点的方向。这一点仅在 [focal] 与 [center] 不相等，或 [focalRadius] > 0.0 时才有意义（因为在其他情况下，视觉效果与普通放射状渐变完全相同）。需要特别避免的一种情况是：当 [focalRadius] > 0.0 时，[focal] 和 [center] 同时解析为 [Offset.zero]。在这种情况下，框架将无法创建有效的 shader。

[colors] 由一个 [Color] 对象列表描述，其中必须至少包含两种颜色。如果指定了 [stops] 列表，其长度必须与 [colors] 相同，它以 0.0 到 1.0 之间的分数表示半径上的位置，为每个颜色 stop 生成对应的同心圆环。如果为 null，则假定为均匀分布。

超出 [center] 半径 [radius] 之外的画布区域会按 [tileMode] 进行着色。

通常此类会与负责绘制的 [BoxDecoration] 搭配使用。若要直接使用 [RadialGradient] 在画布上绘制，请参阅 [createShader]。

{@tool snippet}

以下函数绘制出一幅看起来像蓝天中太阳的渐变图案。

```dart
void paintSky(Canvas canvas, Rect rect) {
  const RadialGradient gradient = RadialGradient(
    center: Alignment(0.7, -0.6), // near the top right
    radius: 0.2,
    colors: <Color>[
      Color(0xFFFFFF00), // yellow sun
      Color(0xFF0099FF), // blue sky
    ],
    stops: <double>[0.4, 1.0],
  );
  // rect is the area we are painting over
  final Paint paint = Paint()
    ..shader = gradient.createShader(rect);
  canvas.drawRect(rect, paint);
}
```

{@end-tool}

另请参阅：

- [LinearGradient]，以平行线的形式呈现渐变，并附有一个展示 [Gradient] 对象另一种用法的示例。
- [SweepGradient]，以围绕中心点扫过的弧形呈现渐变。
- [BoxDecoration]，可以在其 [BoxDecoration.gradient] 属性中使用 [RadialGradient]。
- [CustomPainter]，展示了如何在自定义画笔中使用上述示例代码。

## 构造函数

### new

```dart
const RadialGradient({
  AlignmentGeometry center = Alignment.center,
  double radius = 0.5,
  required List<Color> colors,
  List<double>? stops,
  TileMode tileMode = TileMode.clamp,
  AlignmentGeometry? focal,
  double focalRadius = 0.0,
  GradientTransform? transform,
})
```

创建一个放射状渐变。

如果 [stops] 不为 null，其长度必须与 [colors] 相同。

## 静态方法

### lerp

```dart
RadialGradient? lerp(RadialGradient? a, RadialGradient? b, double t)
```

在两个 [RadialGradient] 之间进行线性插值。

如果其中一个渐变为 null，此函数会从一个（使用 [scale]）在 [center]、[radius]、[stops] 和 [tileMode] 上与另一个渐变匹配、[colors] 相同但完全透明的渐变开始插值。

如果两个渐变都不为 null，它们的 [colors] 数量必须相同。

`t` 参数表示在时间线上的位置：0.0 表示插值尚未开始，返回 `a`（或与 `a` 等效的值）；1.0 表示插值已完成，返回 `b`（或与 `b` 等效的值）；介于两者之间的值表示插值处于 `a` 与 `b` 之间时间线上的相应位置。插值可以外推到 0.0 和 1.0 之外，因此负值和大于 1.0 的值也是合法的（例如 [Curves.elasticInOut] 这类曲线就很容易生成这样的值）。

`t` 的取值通常来自 [Animation<double>]，例如 [AnimationController]。

## 实例属性

### center

渐变的中心点，作为一个偏移量表示在描述该渐变的 (-1.0, -1.0) 到 (1.0, 1.0) 正方形内的位置，该正方形会被映射到绘制盒上。

例如，对齐值为 (0.0, 0.0) 会将放射状渐变的中心置于盒子的正中央。

如果它是一个 [Alignment]，则以从坐标 (0.0, 0.0) 出发的向量表示，该坐标空间将绘制盒的中心映射为 (0.0, 0.0)，右下角映射为 (1.0, 1.0)。

它也可以是一个 [AlignmentDirectional]，其中 start 在从左到右的语境中对应左侧，在从右到左的语境中对应右侧。如果此处提供了依赖文本方向的值，则调用 [createShader] 方法时必须提供 [TextDirection]。

### focal

渐变的焦点。如果指定了此值，渐变看起来会沿着从 [center] 到该焦点的向量方向聚焦。

坐标的映射方式请参阅 [center] 的说明。

如果指定了此值且 [focalRadius] > 0.0，应注意确保此值与 [center] 不会同时解析为 [Offset.zero]，否则将无法创建有效的渐变。

### focalRadius

渐变焦点的半径，以绘制盒最短边的分数表示。

例如，如果在一个宽 100.0 像素、高 200.0 像素的盒子上绘制放射状渐变，半径为 1.0 时，1.0 这个 stop 会被放置在距 [focal] 点 100.0 像素处。

如果指定了此值且大于 0.0，则 [focal] 或 [center] 二者中必须有一个不会解析为 [Offset.zero]，否则将无法创建有效的渐变。

### radius

渐变的半径，以绘制盒最短边的分数表示。

例如，如果在一个宽 100.0 像素、高 200.0 像素的盒子上绘制放射状渐变，半径为 1.0 时，1.0 这个 stop 会被放置在距 [center] 100.0 像素处。

### tileMode

此渐变在距 [center] 半径 [radius] 像素的外环之外的区域应如何平铺该平面。

详情参阅 [TileMode]。

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_clamp_radial.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_decal_radial.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_mirror_radial.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_repeated_radial.png)

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_clamp_radialWithFocal.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_decal_radialWithFocal.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_mirror_radialWithFocal.png) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/tile_mode_repeated_radialWithFocal.png)

## 实例方法

### scale

```dart
RadialGradient scale(double factor)
```

override
返回一个新的 [RadialGradient]，其颜色按给定因子缩放。

由于被缩放的是 Color 的 alpha 分量，因子为 0.0 或更小时，得到的渐变将完全透明。
</content>
