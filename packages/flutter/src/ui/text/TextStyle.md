---
title: TextStyle
slug: TextStyle-class
---

一个不透明对象，决定文本的大小、位置和渲染方式。

另请参阅：

- [TextStyle](https://api.flutter.dev/flutter/painting/TextStyle-class.html)，[painting] 库中的类。

## 构造函数

### new

```dart
TextStyle({
  Color? color,
  TextDecoration? decoration,
  Color? decorationColor,
  TextDecorationStyle? decorationStyle,
  double? decorationThickness,
  FontWeight? fontWeight,
  FontStyle? fontStyle,
  TextBaseline? textBaseline,
  String? fontFamily,
  List<String>? fontFamilyFallback,
  double? fontSize,
  double? letterSpacing,
  double? wordSpacing,
  double? height,
  TextLeadingDistribution? leadingDistribution,
  Locale? locale,
  Paint? background,
  Paint? foreground,
  List<Shadow>? shadows,
  List<FontFeature>? fontFeatures,
  List<FontVariation>? fontVariations,
})
```

创建一个新的 TextStyle 对象。

- `color`：绘制文本时使用的颜色。如果指定了此值，`foreground` 必须为空。
- `decoration`：在文本附近绘制的装饰（例如下划线）。
- `decorationColor`：绘制文本装饰时使用的颜色。
- `decorationStyle`：绘制文本装饰时采用的样式（例如虚线）。
- `decorationThickness`：装饰线的粗细，是对字体指定粗细的一个倍数。
- `fontWeight`：绘制文本时使用的字重（例如粗体）。
- `fontStyle`：绘制字母时使用的字体变体（例如斜体）。
- `fontFamily`：绘制文本时使用的字体名称（例如 Roboto）。如果提供了 `fontFamilyFallback` 而未提供 `fontFamily`，则 `fontFamilyFallback` 中的第一个字体族会取代首选字体族的位置。当优先级更高的字体找不到或不包含某个字形时，会使用优先级更低的字体。
- `fontFamilyFallback`：一个有序的后备字体名称列表，当优先级更高的字体中找不到某个字形时，会依次使用此列表中的字体。当 `fontFamily` 为空时，此列表中的第一个字体族会作为首选字体使用。内部实现上，`fontFamily` 会被拼接到此列表的最前面。如果既未通过 `fontFamilyFallback`（为空或空列表）也未通过 `fontFamily` 提供任何字体族，则会使用平台默认字体。
- `fontSize`：绘制文本时使用的字形大小（以逻辑像素表示）。
- `letterSpacing`：每个字母之间要添加的间距（以逻辑像素表示）。
- `wordSpacing`：每段连续空白（即每个单词之间）要添加的间距（以逻辑像素表示）。
- `textBaseline`：此文本片段与其父文本片段之间应对齐的公共基线，对于根文本片段，则是与行框对齐的基线。
- `height`：此文本片段的高度，以字号的倍数表示。将 `height` 设为 `kTextHeightNone` 会使行高采用字体定义的高度，该高度可能并不精确等于 fontSize 的高度。
- `leadingDistribution`：当 `height` 被设为非空、且不是 `kTextHeightNone` 的值时，额外的垂直空间应如何分布在文本上方和下方。如果未指定，默认为该段落的 [TextHeightBehavior]。
- `locale`：用于选择特定地区字形的 locale。
- `background`：作为文本背景绘制的画笔。
- `foreground`：用于绘制文本的画笔。如果指定了此值，`color` 必须为空。
- `fontFeatures`：应用于文本的字体特性。
- `fontVariations`：应用于文本的字体变体。
