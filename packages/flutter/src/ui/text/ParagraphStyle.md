---
title: ParagraphStyle
slug: ParagraphStyle-class
---

一个不透明对象，决定 [ParagraphBuilder] 用于在文本 [Paragraph] 中定位各行的配置。

## 构造函数

### new

```dart
ParagraphStyle({
  TextAlign? textAlign,
  TextDirection? textDirection,
  int? maxLines,
  String? fontFamily,
  double? fontSize,
  double? height,
  TextHeightBehavior? textHeightBehavior,
  FontWeight? fontWeight,
  FontStyle? fontStyle,
  StrutStyle? strutStyle,
  String? ellipsis,
  Locale? locale,
})
```

创建一个新的 ParagraphStyle 对象。

- `textAlign`：文本在段落各行内的对齐方式。如果最后一行被省略号截断（参阅下方的 `ellipsis`），对齐方式会在该行被截断之后、添加省略号之前应用。参阅：https://github.com/flutter/flutter/issues/9819

- `textDirection`：文本的方向性，从左到右（例如挪威语）或从右到左（例如希伯来语）。它控制该段落的整体方向性，以及 `textAlign` 字段中 [TextAlign.start] 和 [TextAlign.end] 的含义。

- `maxLines`：绘制的最大行数，超过此数量的行会被静默丢弃。例如，如果 `maxLines` 为 1，则只渲染一行。如果 `maxLines` 为空但 `ellipsis` 非空，则第一行超出宽度约束之后的所有行都会被丢弃。这里的宽度约束是传给 [Paragraph.layout] 方法的 [ParagraphConstraints] 对象中设置的约束。

- `fontFamily`：在没有 `textStyle` 附加到某个 span 时，绘制文本所使用的字体族名称。

- `fontSize`：绘制文本时使用的后备字形大小（以逻辑像素表示）。在没有 [TextStyle] 时使用此值。

- `height`：各 span 的后备高度，以字号的倍数表示。当未通过 [TextStyle.height] 提供高度时，会使用此后备高度。此处省略 `height`（或将其设为 [kTextHeightNone]），并在 [TextStyle] 中同样省略，会使行高采用字体定义的高度，该高度可能并不精确等于 `fontSize` 的高度。

- `textHeightBehavior`：指定 `height` 倍数应如何应用于第一行的上升高度和最后一行的下降高度。

- `leadingDistribution`：指定 `height` 倍数所添加的额外垂直空间应如何分布在文本上方和下方，默认为 [TextLeadingDistribution.proportional]。

- `fontWeight`：绘制文本时使用的字重（例如粗体）。

- `fontStyle`：绘制字母时使用的字体变体（例如斜体）。

- `strutStyle`：strut 的各项属性。strut 定义了一组与最小垂直行高相关的度量，可用于实现更高级的行间距行为。

- `ellipsis`：用于省略溢出文本的字符串。如果 `maxLines` 非空，`ellipsis`（如果有）会应用到最后一个渲染行（如果该行超出宽度约束）；如果 `maxLines` 为空，`ellipsis` 会应用到第一个超出宽度约束的行，后续行则被丢弃。这里的宽度约束是传给 [Paragraph.layout] 方法的 [ParagraphConstraints] 对象中设置的约束。空字符串和 `null` 值被视为等价，都会关闭此行为。

- `locale`：用于选择特定地区字形的 locale。
