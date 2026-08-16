---
title: ShapeDecoration
slug: ShapeDecoration-class
---

一个不可变的描述，说明如何绘制任意形状。

[ShapeDecoration] 类提供了一种绘制 [ShapeBorder] 的方式，可选地用颜色或渐变填充它、可选地在其中绘制图像，还可选地投射阴影。

{@tool snippet}

以下示例使用 widgets 层的 [Container] 组件，绘制一个带有 24 像素多彩描边的白色矩形，内部包含文本 "RGB"：

```dart
Container(
  decoration: ShapeDecoration(
    color: Colors.white,
    shape: Border.all(
      color: Colors.red,
      width: 8.0,
    ) + Border.all(
      color: Colors.green,
      width: 8.0,
    ) + Border.all(
      color: Colors.blue,
      width: 8.0,
    ),
  ),
  child: const Text('RGB', textAlign: TextAlign.center),
)
```

{@end-tool}

另请参阅：

- [DecoratedBox] 和 [Container]，可以用 [ShapeDecoration] 对象来配置的组件。
- [BoxDecoration]，一个类似的 [Decoration]，专门针对矩形做了优化。
- [ShapeBorder]，在 [shape] 属性中使用的对象的基类。

## 构造函数

### new

```dart
const ShapeDecoration({
  Color? color,
  DecorationImage? image,
  Gradient? gradient,
  List<BoxShadow>? shadows,
  required ShapeBorder shape,
})
```

创建一个形状装饰。

- 如果 [color] 为 null，此装饰不会绘制背景色。
- 如果 [gradient] 为 null，此装饰不会绘制渐变。
- 如果 [image] 为 null，此装饰不会绘制背景图像。
- 如果 [shadows] 为 null，此装饰不会绘制阴影。

[color] 和 [gradient] 属性互斥，两者中至少要有一个为 null。

### fromBoxDecoration

```dart
ShapeDecoration.fromBoxDecoration(BoxDecoration source)
```

创建一个配置与 [BoxDecoration] 匹配的形状装饰。

对于 [BoxDecoration] 能够描述的形状，[BoxDecoration] 类的效率比 [ShapeDecoration] 类更高，因为 [ShapeDecoration] 需要支持任意形状，因此必须更通用。不过，有些情况下仍然需要 [ShapeDecoration]，例如调用 [ShapeDecoration.lerp] 在不同形状之间过渡时（比如从 [CircleBorder] 过渡到 [RoundedRectangleBorder]；[BoxDecoration] 类无法为从 [BoxShape.circle] 到 [BoxShape.rectangle] 的过渡设置动画）。

## 静态方法

### lerp

```dart
ShapeDecoration? lerp(
  ShapeDecoration? a,
  ShapeDecoration? b,
  double t,
)
```

在两个形状之间线性插值。

分别对该装饰的每个参数进行插值。

如果两个值都为 null，则返回 null。否则返回一个非空值，其中为 null 的参数会被当作字段全部为 null 的 [ShapeDecoration]（包括通常不能为 null 的 [shape]）处理。

{@macro dart.ui.shadow.lerp}

另请参阅：

- [Decoration.lerp]，可以在任意两种类型的 [Decoration] 之间插值，不限于 [ShapeDecoration]。
- [lerpFrom] 和 [lerpTo]，用于实现 [Decoration.lerp]，在两个 [ShapeDecoration] 之间，或 [ShapeDecoration] 与 null 之间插值时会使用 [ShapeDecoration.lerp]。

## 实例属性

### color

用于填充形状背景的颜色。

该颜色位于 [image] 之下。

如果指定了 [gradient]，则 [color] 必须为 null。

### gradient

填充形状时使用的渐变。

该渐变位于 [image] 之下。

如果指定了 [color]，则 [gradient] 必须为 null。

### image

在形状内部绘制的图像（会被裁剪至形状轮廓）。

该图像绘制在 [color] 或 [gradient] 之上。

### padding

override
no setter
[shape] 的边框所占据的内缩空间。

此值可能会产生误导。参见 [ShapeBorder.dimensions] 处的讨论。

### shadows

[shape] 投射的阴影列表。

另请参阅：

- [kElevationToShadow]，Material Design 中一些预定义的阴影。
- [PhysicalModel]，一个用于显示阴影的组件。

### shape

用于填充 [color]、[gradient] 和 [image]，并投射 [shadows] 的形状。

多个形状可以叠加（使用 `+` 运算符）。颜色、渐变和图像会被绘制进指定的最内层形状。

[shape] 属性指定了该装饰的轮廓（边框）。

## 依赖文本方向的形状

某些 [ShapeBorder] 子类对 [TextDirection] 敏感。提供给边框（例如其 [ShapeBorder.paint] 方法）的方向，是通过 [BoxPainter] 的 [BoxPainter.paint] 方法传入的 [ImageConfiguration]（[ImageConfiguration.textDirection]）中指定的方向。调用 [createBoxPainter] 时即可获得该 [BoxPainter]。

当 [ShapeDecoration] 与 [Container] 组件或 [DecoratedBox] 组件（[Container] 内部即使用了它）搭配使用时，[ImageConfiguration] 中指定的 [TextDirection] 是通过 [createLocalImageConfiguration]，从周围环境中的 [Directionality] 获取的。
