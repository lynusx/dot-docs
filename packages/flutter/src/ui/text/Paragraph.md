---
title: Paragraph
slug: Paragraph-class
---

一段文本段落。

段落会保留文本中每个字形的大小和位置，可以高效地调整大小和绘制。

要创建一个 [Paragraph] 对象，请使用 [ParagraphBuilder]。

可以使用 [Canvas.drawParagraph] 方法将段落显示在 [Canvas] 上。

## 实例属性

### alphabeticBaseline

无设置器（no setter）
从段落顶部到第一行字母基线的距离，以逻辑像素表示。

### debugDisposed

无设置器（no setter）
此底层 picture 的引用是否已被 [dispose]。

此属性只有在启用断言时才返回有效值，不得在其他情况下使用。

### didExceedMaxLines

无设置器（no setter）
如果还有更多垂直方向的内容、但文本已被截断，则为 `true`——截断原因可能是已达到 `maxLines` 行文本，也可能是 `maxLines` 为空、`ellipsis` 非空，且其中一行超出了宽度约束。

参阅 [ParagraphStyle.new] 处关于 `maxLines` 和 `ellipsis` 参数的讨论。

### height

无设置器（no setter）
此段落占用的垂直空间量。

只有在调用过 [layout] 之后才有效。

### ideographicBaseline

无设置器（no setter）
从段落顶部到第一行表意文字基线的距离，以逻辑像素表示。

### longestLine

无设置器（no setter）
该段落中最左侧字形的左边缘到最右侧字形的右边缘之间的距离。

只有在调用过 [layout] 之后才有效。

### maxIntrinsicWidth

无设置器（no setter）
返回超过此宽度后，继续增加宽度也不会再减小高度的最小宽度。

只有在调用过 [layout] 之后才有效。

### minIntrinsicWidth

无设置器（no setter）
此段落在不至于绘制不下其内容的前提下，可以达到的最小宽度。

只有在调用过 [layout] 之后才有效。

### numberOfLines

无设置器（no setter）
该段落中可见行的总数。

返回一个非负数。如果 `maxLines` 非空，[numberOfLines] 的值不会超过 `maxLines`。

### width

无设置器（no setter）
此段落占用的水平空间量。

只有在调用过 [layout] 之后才有效。

## 实例方法

### computeLineMetrics

```dart
List<LineMetrics> computeLineMetrics()
```

返回详细描述每个已布局行各项度量的完整 [LineMetrics] 列表。

在布局完成之前无效。

此方法可能返回大量数据，因此不建议反复调用，应改为缓存结果。

### dispose

```dart
void dispose()
```

释放此对象占用的资源。调用此方法后，该对象将无法继续使用。

### getBoxesForPlaceholders

```dart
List<TextBox> getBoxesForPlaceholders()
```

返回一个包围该段落中所有占位符的文本框列表。

这些方框的顺序与通过 [ParagraphBuilder.addPlaceholder] 传入的顺序相同。

[TextBox] 的坐标相对于段落的左上角，y 值为正表示向下。

### getBoxesForRange

```dart
List<TextBox> getBoxesForRange(
  int start,
  int end, {
  BoxHeightStyle boxHeightStyle = BoxHeightStyle.tight,
  BoxWidthStyle boxWidthStyle = BoxWidthStyle.tight,
})
```

返回一个包围给定文本范围的文本框列表。

[boxHeightStyle] 和 [boxWidthStyle] 参数允许自定义这些方框在垂直和水平方向上的限定方式。这两个样式参数默认均为 tight 选项，会提供紧密贴合的方框，且不考虑任何行间距。

TextBox 的坐标相对于段落的左上角，y 值为正表示向下。

[boxHeightStyle] 和 [boxWidthStyle] 参数不能为空。

各选项的完整说明参阅 [BoxHeightStyle] 和 [BoxWidthStyle]。

### getClosestGlyphInfoForOffset

```dart
GlyphInfo? getClosestGlyphInfoForOffset(Offset offset)
```

返回在段落坐标系中最接近给定 `offset` 的字形对应的 [GlyphInfo]；如果文本为空，或已被完全裁剪或省略，则返回空。

此方法首先查找最接近 `offset.dy` 的行，然后返回该行内最接近字形的 [GlyphInfo]。

### getGlyphInfoAt

```dart
GlyphInfo? getGlyphInfoAt(int codeUnitOffset)
```

返回位于该段落中给定 UTF-16 `codeUnitOffset` 处的 [GlyphInfo]；如果给定的 `codeUnitOffset` 超出可见行范围或已被省略，则返回空。

### getLineBoundary

```dart
TextRange getLineBoundary(TextPosition position)
```

返回给定 [TextPosition] 所在行的 [TextRange]。

换行符（如果有）会作为该范围的一部分被返回。

在布局完成之前无效。

由于需要计算行度量信息，此方法可能开销较大，应谨慎使用。

### getLineMetricsAt

```dart
LineMetrics? getLineMetricsAt(int lineNumber)
```

返回第 `lineNumber` 行的 [LineMetrics]；如果给定的 `lineNumber` 大于或等于 [numberOfLines]，则返回空。

### getLineNumberAt

```dart
int? getLineNumberAt(int codeUnitOffset)
```

返回包含 `codeUnitOffset` 所指向代码单元的那一行的行号。

如果给定的 `codeUnitOffset` 超出范围，或在逻辑上位于最后一个可见码位之后，此方法返回空。这也包括该码位本属于某一可见行、但文本布局库已将其替换为省略号的情况。

如果目标代码单元指向一个引入强制换行的控制字符（最常见的是换行符 `LF`，在字符串中通常表示为转义序列 "\n"），为符合[Unicode 规则](https://unicode.org/reports/tr14/#LB4)，该控制字符本身始终被视为位于"当前"行的末尾，而非新行的开头。

### getPositionForOffset

```dart
TextPosition getPositionForOffset(Offset offset)
```

返回最接近给定偏移量的文本位置。

对于任意给定的 [offset]，此方法始终返回一个 [TextPosition]，即使该 [offset] 并不靠近任何文本，或该段落为空。这在确定用户拖动文本选择手柄时应选中的文本时很有用。

另请参阅：

- [getClosestGlyphInfoForOffset]，返回关于最接近某个 [Offset] 的字符的更多信息。

### getWordBoundary

```dart
TextRange getWordBoundary(TextPosition position)
```

返回给定 [TextPosition] 所在单词的 [TextRange]。

不属于任何单词的字符（如空格、符号和标点）两侧都存在单词边界，此时此方法会返回 (offset, offset+1)。单词边界的更精确定义参阅 Unicode 标准附件 #29：http://www.unicode.org/reports/tr29/#Word_Boundaries

[TextPosition] 被视为一个光标位置，其 [TextPosition.affinity] 用于确定该位置指向哪个字符。例如，对字符串 `string = 'Hello word'`，`TextPosition(offset: 5, affinity: TextPosition.upstream)` 处的单词边界会返回范围 (0, 5)，因为该位置指向字符 'o'，而不是空格。

### layout

```dart
void layout(ParagraphConstraints constraints)
```

计算段落中每个字形的大小和位置。

[ParagraphConstraints] 控制文本允许的最大宽度。
