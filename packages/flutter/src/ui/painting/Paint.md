---
title: Paint
slug: Paint-class
---

对在 [Canvas] 上绘制时所用样式的描述。

[Canvas] 上的大多数 API 都接受一个 [Paint] 对象，用于描述该操作所使用的样式。

## 构造函数

### new

```dart
Paint()
```

构造一个空的 [Paint] 对象，所有字段都初始化为默认值。

### from

```dart
Paint.from(Paint other)
```

构造一个与 [other] 字段相同的新 [Paint] 对象。

对返回对象所做的任何更改都不会影响 [other]，对 [other] 的更改也不会影响返回的对象。

不同后端（例如 Web 与原生）的性能特征可能不同。如果代码对性能敏感，可以考虑先做性能分析，必要时退回到复用单个 [Paint] 对象。

## 实例属性

### blendMode

无设置器（no setter）
绘制形状或合成图层时应用的混合模式。

源颜色来自正在绘制的形状（例如来自 [Canvas.drawPath]）或正在合成的图层（[Canvas.saveLayer] 和 [Canvas.restore] 调用之间绘制的图形内容），如果设置了 [colorFilter]，则是应用该滤镜之后的结果。

目标颜色来自该形状或图层正在合成到的背景。

默认值为 [BlendMode.srcOver]。

另请参阅：

- [Canvas.saveLayer]，调用 [Canvas.restore] 时，会使用其 [Paint] 的 [blendMode] 来合成该图层。
- [BlendMode]，讨论了 [Canvas.saveLayer] 与 [blendMode] 的配合使用。

### color

无设置器（no setter）
描边或填充形状时使用的颜色。

默认值为不透明黑色。

另请参阅：

- [style]，控制是描边、填充还是两者都做。
- [colorFilter]，会覆盖 [color]。
- [shader]，会用更复杂的效果覆盖 [color]。

合成时不会使用此颜色。要为图层着色，应使用 [colorFilter]。

### colorFilter

无设置器（no setter）
绘制形状或合成图层时应用的颜色滤镜。

详情参阅 [ColorFilter]。

绘制形状时，[colorFilter] 会覆盖 [color] 和 [shader]。

### filterQuality

无设置器（no setter）
控制采样位图（如使用 [ImageShader] 时），或绘制图像（如使用 [Canvas.drawImage]、[Canvas.drawImageRect]、[Canvas.drawImageNine] 或 [Canvas.drawAtlas] 时）在性能与质量之间的取舍。

默认值为 [FilterQuality.none]。

### imageFilter

无设置器（no setter）
绘制光栅图像时使用的 [ImageFilter]。

例如，要在使用 [Canvas.drawImage] 时对图像做模糊处理，可应用一个 [ImageFilter.blur]：

```dart
void paint(Canvas canvas, Size size) {
  canvas.drawImage(
    _image,
    ui.Offset.zero,
    Paint()..imageFilter = ui.ImageFilter.blur(sigmaX: 0.5, sigmaY: 0.5),
  );
}
```

另请参阅：

- [MaskFilter]，用于绘制几何图形。

### invertColors

无设置器（no setter）
绘制图像时是否反转其颜色。

反转图像颜色会应用一个新的颜色滤镜，它会与用户提供的任何颜色滤镜组合。此功能主要用于在 iOS 上实现智能反色。

### isAntiAlias

无设置器（no setter）
是否对画布上绘制的线条和图像应用抗锯齿。

默认值为 `true`。

### maskFilter

无设置器（no setter）
在形状绘制完成之后、合成到图像之前，对其应用的遮罩滤镜（例如模糊）。

详情参阅 [MaskFilter]。

### shader

无设置器（no setter）
描边或填充形状时使用的着色器。

如果此值为 `null`，则改用 [color]。

另请参阅：

- [Gradient]，一种绘制颜色渐变的着色器。
- [ImageShader]，一种平铺 [Image] 的着色器。
- [colorFilter]，会覆盖 [shader]。
- [color]，当 [shader] 和 [colorFilter] 都为空时使用。

### strokeCap

无设置器（no setter）
[style] 设为 [PaintingStyle.stroke] 时，绘制线条端点使用的收尾方式。

默认值为 [StrokeCap.butt]，即不带端点。

### strokeJoin

无设置器（no setter）
线段连接处使用的收尾方式。

这适用于 [style] 设为 [PaintingStyle.stroke] 时绘制的路径，不适用于用 [Canvas.drawPoints] 绘制成线条的点。

默认值为 [StrokeJoin.miter]，即尖角。

以下是几种连接方式的示例：

{@animation 300 300 https://flutter.github.io/assets-for-api-docs/assets/dart-ui/miter_4_join.mp4}

{@animation 300 300 https://flutter.github.io/assets-for-api-docs/assets/dart-ui/round_join.mp4}

{@animation 300 300 https://flutter.github.io/assets-for-api-docs/assets/dart-ui/bevel_join.mp4}

上图中线段中心着色是为了突出显示连接处；正常使用时连接处颜色与线条相同。

另请参阅：

- [strokeMiterLimit]，用于控制此值设为 [StrokeJoin.miter] 时，何时用斜角替代尖角。
- [strokeCap]，用于控制描边端点处绘制的内容。
- [StrokeJoin]，查看线条连接方式的完整列表。

### strokeMiterLimit

无设置器（no setter）
当连接方式设为 [StrokeJoin.miter] 且 [style] 设为 [PaintingStyle.stroke] 时，线段上绘制尖角的限制值。如果超出此限制，则会改为绘制 [StrokeJoin.bevel] 斜角连接。如下图所示，如果线段之间的夹角带有动画效果，这可能导致路径拐角处出现某种"跳变"。

此限制以尖角长度的上限来表示。

默认值为 4.0。将此限制设为零，会导致始终使用 [StrokeJoin.bevel] 斜角连接。

{@animation 300 300 https://flutter.github.io/assets-for-api-docs/assets/dart-ui/miter_0_join.mp4}

{@animation 300 300 https://flutter.github.io/assets-for-api-docs/assets/dart-ui/miter_4_join.mp4}

{@animation 300 300 https://flutter.github.io/assets-for-api-docs/assets/dart-ui/miter_6_join.mp4}

上图中线段中心着色是为了突出显示连接处；正常使用时连接处颜色与线条相同。

另请参阅：

- [strokeJoin]，用于控制线段连接处使用的收尾方式。
- [strokeCap]，用于控制描边端点处绘制的内容。

### strokeWidth

无设置器（no setter）
[style] 设为 [PaintingStyle.stroke] 时，绘制边缘的宽度。此宽度以逻辑像素表示，沿垂直于路径方向的方向度量。

默认值为 0.0，对应细如发丝的宽度。

### style

无设置器（no setter）
是绘制形状内部、形状边缘，还是两者都绘制。

默认值为 [PaintingStyle.fill]。
