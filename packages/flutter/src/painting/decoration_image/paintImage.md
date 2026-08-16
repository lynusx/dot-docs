---
title: paintImage
slug: paintImage-function
---

```dart
void paintImage({
  required Canvas canvas,
  required Rect rect,
  required ui.Image image,
  String? debugImageLabel,
  double scale = 1.0,
  double opacity = 1.0,
  ColorFilter? colorFilter,
  BoxFit? fit,
  Alignment alignment = Alignment.center,
  Rect? centerSlice,
  ImageRepeat repeat = ImageRepeat.noRepeat,
  bool flipHorizontally = false,
  bool invertColors = false,
  FilterQuality filterQuality = FilterQuality.medium,
  bool isAntiAlias = false,
  BlendMode blendMode = BlendMode.srcOver,
})
```

在画布上的给定矩形区域内绘制图像。

各参数含义如下：

- `canvas`：图像将被绘制到的画布。

- `rect`：图像将被绘制到的画布区域。图像可能不会填满整个矩形（例如，取决于 `fit`）。若 `rect` 为空，则不绘制任何内容。

- `image`：要绘制到画布上的图像。

- `scale`：每个逻辑像素对应的图像像素数。

- `opacity`：绘制图像到画布上时使用的不透明度。

- `colorFilter`：若非 null，则为绘制图像时应用的颜色滤镜。

- `fit`：图像应如何嵌入到 `rect` 中。若为 null，默认行为取决于 `centerSlice`：若 `centerSlice` 也为 null，则默认行为为 [BoxFit.scaleDown]；若 `centerSlice` 非 null，则默认行为为 [BoxFit.fill]。详情参见 [BoxFit]。

- `alignment`：应用 `fit` 后得到的目标矩形在 `rect` 内的对齐方式。例如，若 `fit` 为 [BoxFit.contain]，`alignment` 为 [Alignment.bottomRight]，则图像会在 `rect` 内尽可能大，并将其右下角置于 `rect` 的右下角。默认值为 [Alignment.center]。

- `centerSlice`：图像会被拆分为九个部分绘制，拆分方式是画两条水平线和两条垂直线，`centerSlice` 描述的是这四条线两两相交所形成的矩形（这样便形成一个 3×3 的区域网格，中心区域由 `centerSlice` 描述）。位于四角的四个区域会按原样（不缩放）绘制在应用 `fit` 后得到的目标矩形的四个角上；其余五个区域会被拉伸，以在保持相对位置的同时精确覆盖目标矩形。另请参阅 [Canvas.drawImageNine]。

- `repeat`：若图像未填满 `rect`，指定是否以及如何重复绘制图像以填满 `rect`。默认情况下图像不会重复绘制。详情参见 [ImageRepeat]。

- `flipHorizontally`：是否水平翻转图像。这偶尔用于在从右到左的环境中，展示原本为从左到右语言环境设计的图像（反之亦然）。使用此选项时需注意，不要翻转带有固定阴影、文字或其他翻转后会显得不正确的效果的图像。

- `invertColors`：反转图像颜色会对画笔应用一个新的颜色滤镜。若已指定了其他颜色滤镜，反转操作会在其之后应用。此功能主要用于实现 iOS 上的智能反转。

- `filterQuality`：用于更改缩放图像时的质量。默认值为 [FilterQuality.medium]。

另请参阅：

- [paintBorder]，在画布上的矩形四周绘制边框。
- [DecorationImage]，保存调用此函数所需的配置。
- [BoxDecoration]，使用此函数绘制 [DecorationImage]。
