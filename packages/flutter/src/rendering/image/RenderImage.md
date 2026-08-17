---
title: RenderImage
slug: RenderImage-class
---

渲染树中的图像。

渲染图像会尝试为自身找到一个既符合给定约束、又能保持图像固有宽高比的大小。

图像使用 [paintImage] 进行绘制，该方法更详细地说明了此类各个字段的含义。

## 构造函数

### new

```dart
RenderImage({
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
  TextDirection? textDirection,
  bool invertColors = false,
  bool isAntiAlias = false,
  FilterQuality filterQuality = FilterQuality.medium,
  BlendMode blendMode = BlendMode.srcOver,
})
```

创建一个显示图像的渲染盒子。

如果 [alignment] 需要解析，或者 [matchTextDirection] 为 true，则 [textDirection] 参数不能为 null。

## 实例属性

### alignment

无 setter
图像在其边界内的对齐方式。

如果将其设为依赖文本方向的值，[textDirection] 不能为 null。

### blendMode

无 setter
在绘制到画布上时，用于将图像与目标进行合成。该值会转发给 [paintImage]。

默认为 [BlendMode.srcOver]。

另请参阅：

- [BlendMode]，其中包含每种混合模式效果的图示。

### centerSlice

无 setter
九宫格图像的中心切片。

中心切片内的图像区域会被水平和垂直方向同时拉伸，以适应图像的目标大小。中心切片上方和下方的图像区域只会被水平拉伸，中心切片左侧和右侧的图像区域只会被垂直拉伸。

### color

无 setter
如果非 null，此颜色会使用 [colorBlendMode] 与每个图像像素混合。

### colorBlendMode

无 setter
用于将 [color] 与此图像合成。

默认值为 [BlendMode.srcIn]。就混合模式而言，[color] 是源，此图像是目标。

另请参阅：

- [BlendMode]，其中包含每种混合模式效果的图示。

### debugImageLabel

用于标识图像来源的字符串。

### filterQuality

无 setter
用于设置图像的 filterQuality。

默认为 [FilterQuality.medium]。

### fit

无 setter
如何将图像嵌入布局期间分配的空间。

默认值因其他字段而异。详见 [paintImage] 处的讨论。

### height

无 setter
如果非 null，则要求图像具有此高度。

如果为 null，图像会选择最能保持其固有宽高比的大小。

### image

无 setter
要显示的图像。

### invertColors

无 setter
是否反转图像的颜色。

反转图像颜色会对绘制应用一个新的颜色滤镜。如果已指定了另一个颜色滤镜，反转会在其之后应用。这主要用于在 iOS 上实现智能反转。

### isAntiAlias

无 setter
是否以抗锯齿方式绘制图像。

抗锯齿可以缓解图像旋转时出现的锯齿状伪影。

### matchTextDirection

无 setter
是否按照 [TextDirection] 的方向绘制图像。

如果为 true，则在 [TextDirection.ltr] 语境下，图像会以原点位于左上角绘制（图像的“正常”绘制方向）；在 [TextDirection.rtl] 语境下，图像会在水平方向上以 -1 的缩放系数绘制，使原点位于右上角。

这偶尔用于在从右到左的环境中显示为从左到右的语言环境设计的图像。使用此选项时要小心，不要翻转带有完整阴影、文字或其他效果的图像，否则翻转后会显得不正确。

如果将其设为 true，[textDirection] 不能为 null。

### opacity

无 setter
如果非 null，在绘制到画布之前，会将 [Animation] 的值与每个图像像素的不透明度相乘。

### repeat

无 setter
如果图像未填满其布局边界，应如何重复该图像。

### scale

无 setter
指定图像的缩放比例。

在确定图像的最佳显示大小时使用。

### textDirection

无 setter
用于解析 [alignment] 的文本方向。

可以将其改为 null，但只有在 [alignment] 和 [matchTextDirection] 属性已改为不依赖方向的值之后才可以。

### width

无 setter
如果非 null，则要求图像具有此宽度。

如果为 null，图像会选择最能保持其固有宽高比的大小。
