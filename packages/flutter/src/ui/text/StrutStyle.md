---
title: StrutStyle
slug: StrutStyle-class
---

另请参阅：

- [StrutStyle](https://api.flutter.dev/flutter/painting/StrutStyle-class.html)，[painting] 库中的类。

## 构造函数

### new

```dart
StrutStyle({
  String? fontFamily,
  List<String>? fontFamilyFallback,
  double? fontSize,
  double? height,
  TextLeadingDistribution? leadingDistribution,
  double? leading,
  FontWeight? fontWeight,
  FontStyle? fontStyle,
  bool? forceStrutHeight,
})
```

创建一个新的 StrutStyle 对象。

- `fontFamily`：绘制文本时使用的字体名称（例如 Roboto）。

- `fontFamilyFallback`：一个有序的字体族名称列表，当 `fontFamily` 中的字体找不到时，会按此列表依次查找。

- `fontSize`：绘制文本时使用的字形大小（以逻辑像素表示）。

- `height`：行框的最小高度，以字号的倍数表示。当 `fontSize` 非空时，段落各行的高度至少为 `(height + leading) * fontSize`。省略 `height`（或将其设为 [kTextHeightNone]）会使最小行高采用字体定义的高度，该高度可能并不精确等于 `fontSize` 的高度。当 `fontSize` 为空时，不存在最小行高。由于基线对齐或过大的 [TextStyle.fontSize] 导致的高大字形，可能使布局后的实际行高超过此处指定的值。此属性生效必须提供 `fontSize`。

- `leading`：行与行之间的最小行距，以字号的倍数表示。此属性生效必须提供 `fontSize`。此属性添加的行距会均匀分布在文本上方和下方，与 `leadingDistribution` 无关。

- `leadingDistribution`：`height` 倍数所添加的额外垂直空间应如何分布在文本上方和下方，独立于 `leading`（`leading` 总是均匀分布在文本上方和下方）。默认为该段落 [TextHeightBehavior] 的行距分布方式。

- `fontWeight`：绘制文本时使用的字重（例如粗体）。

- `fontStyle`：绘制字母时使用的字体变体（例如斜体）。

- `forceStrutHeight`：为 `true` 时，段落会强制所有行从基线到基线之间恰好为 `(height + leading) * fontSize` 高，此时 [TextStyle] 将无法再影响行高，任何过高的字形都可能与上方的行重叠。如果指定了 `fontFamily`，第一行的总上升高度将取 `fontFamily` 的 `上升高度 + 半行距` 与 `(height + leading) * fontSize` 二者中的较小值；否则将由第一段文本的上升高度加半行距决定。
