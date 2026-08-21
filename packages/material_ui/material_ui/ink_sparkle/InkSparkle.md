---
title: InkSparkle
slug: InkSparkle-class
---

开始一个 Material 3 的墨水闪烁涟漪效果（ink sparkle ripple），以相对于 [referenceBox] 的点击或单击位置为中心。

要使用此效果，将 [splashFactory] 的实例传给 Material [ThemeData] 或任何具有 `splashFactory` 参数的组件（例如按钮）的 `splashFactory` 参数：

- [ElevatedButton]
- [TextButton]
- [OutlinedButton]

[controller] 参数通常通过 `Material.of(context)` 获取。

如果 `containedInkWell` 为 true，则效果的尺寸会适配所在区域的矩形范围，绘制时也会被裁剪到该范围内。此区域矩形是 `rectCallback`（如果提供）返回的矩形，否则是 [referenceBox] 的边界。

如果 `containedInkWell` 为 false，则 `rectCallback` 应为 null。墨水涟漪只会被裁剪到 [Material] 的边缘。这是默认行为。

当涟漪被移除时，会调用 [onRemoved]。

<callout-box>

一般用法是将 [InkSparkle.splashFactory] 传给按钮样式或 [ThemeData] 的 `splashFactory` 参数。

```dart
ElevatedButton(
  style: ElevatedButton.styleFrom(splashFactory: InkSparkle.splashFactory),
  child: const Text('Sparkle!'),
  onPressed: () { },
)
```

</callout-box>

## 构造函数

### new

```dart
InkSparkle({
  required MaterialInkController controller,
  required RenderBox referenceBox,
  required super.color,
  required Offset position,
  required TextDirection _textDirection,
  bool containedInkWell = true,
  RectCallback? rectCallback,
  BorderRadius? borderRadius,
  super.customBorder,
  double? radius,
  VoidCallback? onRemoved,
  double? turbulenceSeed,
})
```

开始一个闪烁涟漪效果，以相对于 [referenceBox] 的 [position] 为中心。

[color] 定义涟漪本身的颜色。闪烁光点始终为白色。

[controller] 参数通常通过 `Material.of(context)` 获取。

如果 [customBorder] 不为 null，[textDirection] 会被它使用。这样一来，如果 [customBorder] 的路径是用"起始（start）"和"结束（end）"而不是"左（left）"和"右（right）"来表达的，也能正确定义其路径。

如果 [containedInkWell] 为 true，则涟漪的尺寸会适配所在区域的矩形范围，绘制时也会被裁剪到该范围内。此区域矩形是 [rectCallback]（如果提供）返回的矩形，否则是 [referenceBox] 的边界。

如果 [containedInkWell] 为 false，则 [rectCallback] 应为 null。墨水涟漪只会被裁剪到 [Material] 的边缘。这是默认行为。

裁剪可以通过以下 3 种方式之一进行：1. 如果提供了 [customBorder]，则使用它来确定裁剪路径。2. 如果 [customBorder] 为 null，且提供了 [borderRadius]，则画布会被根据 [borderRadius] 创建的 [RRect] 裁剪。3. 如果 [borderRadius] 为默认值 [BorderRadius.zero]，则画布会使用 [rectCallback] 裁剪。当涟漪被移除时，会调用 [onRemoved]。

如果不希望使用随机种子来生成湍流和闪烁效果，可以传入 [turbulenceSeed]。默认情况下，种子是一个介于 0.0 到 1000.0 之间的随机数。

湍流（turbulence）是着色器的一项输入，有助于提供更自然、非圆形的"飞溅"效果。

闪烁光点的随机性同样由 [turbulenceSeed] 驱动。闪烁光点在着色器中被识别为"噪声"，并源自伪随机三角形噪声。

## 静态属性

### constantTurbulenceSeedSplashFactory

用于为 [InkWell]、[InkResponse]、Material [Theme] 或 [ButtonStyle] 指定此类型的墨水涟漪效果。

由于传入了 `turbulenceSeed`，同一位置后续多次按压产生的效果将不再是随机的。这可用于测试。

### splashFactory

用于为 [InkWell]、[InkResponse]、Material [Theme] 或 [ButtonStyle] 指定此类型的墨水涟漪效果。

由于未传入 `turbulenceSeed`，同一位置后续多次按压产生的效果将是随机的。
