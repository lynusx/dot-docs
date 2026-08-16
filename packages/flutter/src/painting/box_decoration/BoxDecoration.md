---
title: BoxDecoration
slug: BoxDecoration-class
---

一个不可变的描述，说明如何绘制一个盒子。

[BoxDecoration] 类提供了多种绘制盒子的方式。

盒子拥有一个 [border]（边框）、一个主体，还可能投射 [boxShadow]（阴影）。

盒子的 [shape] 可以是 [BoxShape.circle] 或 [BoxShape.rectangle]。如果是 [BoxShape.rectangle]，则可以使用 [borderRadius] 属性使其成为圆角矩形（[RRect]）。

盒子的主体按图层绘制。最底层是 [color]，填充整个盒子；其上是 [gradient]（渐变），同样填充整个盒子；最后是 [image]，其精确对齐方式由 [DecorationImage] 类控制。

[border] 绘制在主体之上；[boxShadow] 则自然绘制在主体之下。

{@tool snippet}

以下示例将 [BoxDecoration] 应用于一个 [Container] 组件，绘制一张猫头鹰的 [image]，并带有粗黑 [border] 和圆角。

![](https://flutter.github.io/assets-for-api-docs/assets/painting/box_decoration.png)

```dart
Container(
  decoration: BoxDecoration(
    color: const Color(0xff7c94b6),
    image: const DecorationImage(
      image: NetworkImage('https://flutter.github.io/assets-for-api-docs/assets/widgets/owl-2.jpg'),
      fit: BoxFit.cover,
    ),
    border: Border.all(
      width: 8,
    ),
    borderRadius: BorderRadius.circular(12),
  ),
)
```

{@end-tool}

{@template flutter.painting.BoxDecoration.clip}
[shape] 或 [borderRadius] 不会裁剪被装饰的 [Container] 的子组件。如果需要裁剪，请在 [Container] 的子组件位置插入一个裁剪组件（例如 [ClipRect]、[ClipRRect]、[ClipPath]）。请注意，裁剪在性能方面可能开销较大。
{@endtemplate}

另请参阅：

- [DecoratedBox] 和 [Container]，可通过 [BoxDecoration] 对象进行配置的组件。
- [DecoratedSliver]，一个可通过 [BoxDecoration] 配置、并转换为以 sliver 方式渲染的组件。
- [CustomPaint]，一个允许你绘制任意图形的组件。
- [Decoration]，让你可以定义其他装饰的基类。

## 构造函数

### new

```dart
const BoxDecoration({
  Color? color,
  DecorationImage? image,
  BoxBorder? border,
  BorderRadiusGeometry? borderRadius,
  List<BoxShadow>? boxShadow,
  Gradient? gradient,
  BlendMode? backgroundBlendMode,
  BoxShape shape = BoxShape.rectangle,
})
```

创建一个盒子装饰（box decoration）。

- 如果 [color] 为 null，此装饰不绘制背景色。
- 如果 [image] 为 null，此装饰不绘制背景图片。
- 如果 [border] 为 null，此装饰不绘制边框。
- 如果 [borderRadius] 为 null，此装饰会使用效率更高的背景绘制命令。若 [shape] 为 [BoxShape.circle]，则 [borderRadius] 参数必须为 null。
- 如果 [boxShadow] 为 null，此装饰不绘制阴影。
- 如果 [gradient] 为 null，此装饰不绘制渐变。
- 如果 [backgroundBlendMode] 为 null，此装饰使用 [BlendMode.srcOver] 进行绘制。

## 静态方法

### lerp

```dart
BoxDecoration? lerp(BoxDecoration? a, BoxDecoration? b, double t)
```

在两个盒子装饰之间进行线性插值。

对盒子装饰的每个参数分别进行插值。

[shape] 不参与插值。如需在形状之间进行插值，可考虑使用带有不同边框形状的 [ShapeDecoration]。

如果两个值都为 null，则返回 null；否则返回一个非空值。如果其中一个值为 null，则通过对另一个值应用 [scale] 得到结果。如果两个值都非空且 `t == 0.0`，则原样返回 `a`；如果 `t == 1.0`，则原样返回 `b`。否则，通过对各属性分别进行适当的插值来计算结果。

{@macro dart.ui.shadow.lerp}

另请参阅：

- [Decoration.lerp]，可在任意两种类型的 [Decoration] 之间进行插值，不限于 [BoxDecoration]。
- [lerpFrom] 和 [lerpTo]，用于实现 [Decoration.lerp]；在两个 [BoxDecoration] 之间，或在一个 [BoxDecoration] 与 null 之间进行插值时，会用到 [BoxDecoration.lerp]。

## 实例属性

### backgroundBlendMode

应用于盒子背景 [color] 或 [gradient] 的混合模式。

如果未提供 [backgroundBlendMode]，则使用默认的绘制混合模式。

如果未提供 [color] 或 [gradient]，则混合模式不产生任何影响。

### border

在背景 [color]、[gradient] 或 [image] 之上绘制的边框。

遵循 [shape] 和 [borderRadius]。

使用 [Border] 对象来描述不依赖阅读方向的边框。

使用 [BoxBorder] 对象来描述会根据文本是从左到右还是从右到左阅读，而翻转左右两边的边框。

### borderRadius

如果非空，此盒子的圆角将由此 [BorderRadius] 决定。

仅适用于矩形形状的盒子；如果 [shape] 不是 [BoxShape.rectangle]，此属性会被忽略。

{@macro flutter.painting.BoxDecoration.clip}

### boxShadow

此盒子在其身后投射的一组阴影。

阴影遵循盒子的 [shape]。

另请参阅：

- [kElevationToShadow]，Material Design 中一些预定义的阴影。
- [PhysicalModel]，一个用于显示阴影的组件。

### color

用于填充盒子背景的颜色。

该颜色会填充到盒子的 [shape] 中（例如矩形，可能带有 [borderRadius]，或者圆形）。

如果 [gradient] 非空，此属性会被忽略。

[color] 绘制在 [image] 之下。

### gradient

填充盒子时使用的渐变。

如果指定了此属性，[color] 不产生任何效果。

[gradient] 绘制在 [image] 之下。

### image

在背景 [color] 或 [gradient] 之上绘制的图片。

如果 [shape] 为 [BoxShape.circle]，则图片会被裁剪至圆形边界内；如果 [borderRadius] 非空，则图片会按给定的圆角半径被裁剪。

### shape

用于填充背景 [color]、[gradient] 和 [image]，以及投射 [boxShadow] 的形状。

如果此属性为 [BoxShape.circle]，则 [borderRadius] 会被忽略。

[shape] 无法参与插值；在两个 [shape] 不同的 [BoxDecoration] 之间做动画，会导致渲染出现不连续的跳变。如需在两种形状之间进行插值，可考虑使用 [ShapeDecoration] 及不同的 [ShapeBorder]——具体来说，用 [CircleBorder] 代替 [BoxShape.circle]，用 [RoundedRectangleBorder] 代替 [BoxShape.rectangle]。

{@macro flutter.painting.BoxDecoration.clip}

## 实例方法

### copyWith

```dart
BoxDecoration copyWith({
  Color? color,
  DecorationImage? image,
  BoxBorder? border,
  BorderRadiusGeometry? borderRadius,
  List<BoxShadow>? boxShadow,
  Gradient? gradient,
  BlendMode? backgroundBlendMode,
  BoxShape? shape,
})
```

创建此对象的一个副本，并用给定的新值替换指定字段。

### scale

```dart
BoxDecoration scale(double factor)
```

返回一个按给定系数缩放后的新盒子装饰。
