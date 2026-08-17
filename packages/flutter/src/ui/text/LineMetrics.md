---
title: LineMetrics
slug: LineMetrics-class
---

[LineMetrics] 存储段落中单行的度量和统计信息。

这里的度量针对整行，代表该行的最大范围，而非按文本片段或按字形的度量。更详细的度量参阅 [TextBox] 和 [Paragraph.getBoxesForRange]。

应直接从 [Paragraph.computeLineMetrics] 方法获取 [LineMetrics]。

## 构造函数

### new

```dart
LineMetrics({
  required bool hardBreak,
  required double ascent,
  required double descent,
  required double unscaledAscent,
  required double height,
  required double width,
  required double left,
  required double baseline,
  required int lineNumber,
})
```

仅使用指定的值创建一个 [LineMetrics] 对象。

## 实例属性

### ascent

此行根据字体和样式计算出的、相对 [baseline] 的上升高度。

这是最终计算出的上升高度，会受到 strut、高度、缩放，以及个别过高文本片段的影响。

[ascent] 以正值提供，尽管字体中通常将其定义为负值——这是为了确保对这些度量值的运算符号能直接反映预期的符号含义。例如，该行上边缘的 y 坐标为 `baseline - ascent`。

### baseline

此行基线相对于段落顶部的 y 坐标。

段落从顶部到（且包括）此行的下边缘，可以通过 `baseline + descent` 获得。

### descent

此行根据字体和样式计算出的、相对 [baseline] 的下降高度。

这是最终计算出的下降高度，会受到 strut、高度、缩放，以及个别过高文本片段的影响。

该行下边缘的 y 坐标为 `baseline + descent`。

### hardBreak

如果此行以显式换行符（如 `'\n'`）结束，或是该段落的末尾，则为 `true`，否则为 `false`。

### height

此行从上边缘到下边缘的总高度。

等价于 `round(ascent + descent)`。由于舍入会使该值与未舍入的值之间产生亚像素级差异，因此单独提供此值。

### left

此行左边缘的 x 坐标。

右边缘可以通过 `left + width` 获得。

### lineNumber

此行在整个段落中的行号，第一行的索引为零。

例如，第一行是第 0 行，第二行是第 1 行。

### unscaledAscent

此行根据字体和样式计算出的、相对 [baseline] 的上升高度，忽略 [TextStyle.height]。

[unscaledAscent] 以正值提供，尽管字体中通常将其定义为负值——这是为了确保对这些度量值的运算符号能直接反映预期的符号含义。

### width

此行从最左侧字形的左边缘到最右侧字形的右边缘的宽度。

这与段落的宽度不同。

另请参阅：

- [Paragraph.width]，布局期间传入的最大宽度。
- [Paragraph.longestLine]，该段落中最长一行的宽度。
