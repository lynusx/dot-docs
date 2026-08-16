---
title: RawImage
slug: RawImage-class
---

一个直接显示 [dart:ui.Image] 的组件。

图像使用 [paintImage] 进行绘制，该方法更详细地描述了这个类上各个字段的含义。

这个组件不会释放 [image]。该组件的创建者需要在 [RawImage] 不再可构建之后，对 [image] 调用 [dart:ui.Image.dispose]。

`scale` 参数指定了以预期尺寸绘制该图像时使用的线性缩放因子，同时应用于宽度和高度。
{@macro flutter.painting.imageInfo.scale}

该组件很少直接使用。可以考虑改用 [Image]。

## 构造函数

### new

```dart
const RawImage({
  Key? key,
  ui.Image? image,
  String? debugImageLabel,
  double? width,
  double? height,
  double scale = 1.0,
  Color? color,
  Animation<double>? opacity,
  BlendMode? colorBlendMode,
  BoxFit? fit,
  AlignmentGeometry alignment = Alignment.center,
  ImageRepeat repeat = ImageRepeat.noRepeat,
  Rect? centerSlice,
  bool matchTextDirection = false,
  bool invertColors = false,
  FilterQuality filterQuality = FilterQuality.medium,
  bool isAntiAlias = false,
  BlendMode blendMode = BlendMode.srcOver,
})
```

创建一个显示图像的组件。

[scale]、[alignment]、[repeat]、[matchTextDirection] 和 [filterQuality] 参数不能为 null。

## 实例属性

### alignment

如何在其边界内对齐图像。

alignment 会将图像中给定的位置对齐到布局边界中给定的位置。例如，[Alignment] 值为 (-1.0, -1.0) 会将图像对齐到其布局边界的左上角，而 [Alignment] 值为 (1.0, 1.0) 会将图像的右下角与其布局边界的右下角对齐。类似地，值为 (0.0, 1.0) 会将图像底边中点与其布局边界底边的中点对齐。

要显示图像的一部分，可以考虑使用 [CustomPainter] 和 [Canvas.drawImageRect]。

如果 [alignment] 依赖 [TextDirection]（即它是一个 [AlignmentDirectional]），那么作用域内必须存在一个环境中的 [Directionality] 组件。

默认为 [Alignment.center]。

另请参阅：

- [Alignment]，一个包含便捷常量、通常用于指定 [AlignmentGeometry] 的类。
- [AlignmentDirectional]，类似于 [Alignment]，用于指定相对于文本方向的对齐方式。

### blendMode

在绘制到画布上时，用于将图像与目标内容组合的方式。该值会被转发给 [paintImage]。

默认为 [BlendMode.srcOver]。

另请参阅：

- [BlendMode]，其中包含各混合模式效果的图示说明。

### centerSlice

九宫格图像（nine-patch image）的中心切片。

图像中位于中心切片内的区域会同时在水平和垂直方向被拉伸，以适配其目标区域。中心切片上方和下方的图像区域只会在水平方向被拉伸，中心切片左侧和右侧的图像区域只会在垂直方向被拉伸。

### color

如果非 null，该颜色会通过 [colorBlendMode] 与每个图像像素混合。

### colorBlendMode

用于将 [color] 与该图像组合的方式。

默认值为 [BlendMode.srcIn]。就混合模式而言，[color] 是源（source），该图像是目标（destination）。

另请参阅：

- [BlendMode]，其中包含各混合模式效果的图示说明。

### debugImageLabel

标识图像来源的字符串。

### filterQuality

用于设置图像的 filterQuality（滤镜质量）。

默认为 [FilterQuality.medium]。

### fit

如何将图像内接到布局期间分配的空间中。

默认值会根据其他字段而变化。详见 [paintImage] 处的讨论。

### height

如果非 null，要求图像具有此高度。

如果为 null，图像会选择一个最能保持其固有宽高比的尺寸。

### image

要显示的图像。

由于 [RawImage] 是无状态的，它永远不会释放这个图像。[RawImage] 的创建者需要在不再需要该 [RawImage] 时，对这个图像句柄调用 [dart:ui.Image.dispose]。

### invertColors

绘制时是否反转图像的颜色。

反转图像颜色会为该 paint 应用一个新的颜色滤镜。如果已经指定了另一个颜色滤镜，反转会在其之后应用。这主要用于实现 iOS 上的智能反转（smart invert）。

另请参阅：

- 关于 dart:ui 层面的实现，请参阅 [Paint.invertColors]。

### isAntiAlias

绘制图像时是否使用抗锯齿。

抗锯齿可以缓解图像旋转时出现的锯齿状瑕疵。

### matchTextDirection

是否按 [TextDirection] 的方向绘制图像。

如果为 true，那么在 [TextDirection.ltr] 上下文中，图像会以其原点位于左上角绘制（图像"正常"的绘制方向）；而在 [TextDirection.rtl] 上下文中，图像会在水平方向以 -1 的缩放因子绘制，使原点位于右上角。

这偶尔会用于在从右到左的环境中，显示那些是为从左到右语言环境设计的图像。使用这个选项时要小心，不要翻转那些带有整体阴影、文字或其他在翻转后会显得不正确的效果的图像。

如果为 true，作用域内必须存在一个环境中的 [Directionality] 组件。

### opacity

如果非 null，来自 [Animation] 的值会在绘制到画布之前，与每个图像像素的不透明度相乘。

这比使用 [FadeTransition] 来改变图像的不透明度更高效。

### repeat

如何绘制未被图像覆盖的布局边界部分。

### scale

以预期尺寸绘制该图像时使用的线性缩放因子。

该缩放因子同时应用于宽度和高度。

{@macro flutter.painting.imageInfo.scale}

### width

如果非 null，要求图像具有此宽度。

如果为 null，图像会选择一个最能保持其固有宽高比的尺寸。
