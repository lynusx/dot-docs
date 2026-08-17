---
title: RenderParagraph
slug: RenderParagraph-class
---

显示一段文本的渲染对象。

## 构造函数

### new

```dart
RenderParagraph(
  InlineSpan text, {
  TextAlign textAlign = TextAlign.start,
  required TextDirection textDirection,
  bool softWrap = true,
  TextOverflow overflow = TextOverflow.clip,
  @Deprecated(
    'Use textScaler instead. '
    'Use of textScaleFactor was deprecated in preparation for the upcoming nonlinear text scaling support. '
    'This feature was deprecated after v3.12.0-2.0.pre.',
  )
  double textScaleFactor = 1.0,
  TextScaler textScaler = const _UnspecifiedTextScaler(),
  int? maxLines,
  Locale? locale,
  StrutStyle? strutStyle,
  TextWidthBasis textWidthBasis = TextWidthBasis.parent,
  ui.TextHeightBehavior? textHeightBehavior,
  List<RenderBox>? children,
  Color? selectionColor,
  SelectionRegistrar? registrar,
  double devicePixelRatio = 1.0,
})
```

创建一个段落渲染对象。

[maxLines] 属性可以为 null（实际上也默认为 null），但如果它不为 null，则必须大于零。

## 实例属性

### debugHasOverflowShader

no setter
此段落当前是否为其溢出效果使用了 [dart:ui.Shader]。

用于测试此对象，不应在生产环境中使用。

### devicePixelRatio

no setter
每个逻辑像素对应的设备像素数。

部分渲染器（例如 Web 上的 WebParagraph）会用它在缩放比例变化时重新生成文本位图。

### didExceedMaxLines

no setter
布局后文本是否被截断或省略。

此值返回底层 [TextPainter] 的 [TextPainter.didExceedMaxLines]。

只有在 [layout] 之后才有效。

### locale

no setter
供此段落内部的 [TextPainter] 用来选择特定于区域设置的字体。

在某些情况下，同一个 Unicode 字符在不同区域设置下的渲染效果可能不同。例如，"骨"字在中文和日文区域设置下的渲染方式就不同。在这类情况下，可以用 [locale] 来选择特定于区域设置的字体。

### locale

该值可以为 null。

### maxLines

no setter
文本可跨越的最大行数（可选），超出部分会在必要时换行。如果文本超出给定的行数，会根据 [overflow] 和 [softWrap] 进行截断。

### maxLines

该值可以为 null。如果不为 null，则必须大于零。

### overflow

no setter
应如何处理视觉溢出。

### preferredLineHeight

no setter
文本中一行高度的估计值。参见 [TextPainter.preferredLineHeight]。

此值不要求布局是最新的。

### registrar

no setter
此段落将要注册或已经注册到的 [SelectionRegistrar]。

### selectionColor

no setter
绘制选区时使用的颜色。

如果文本不可选（例如 [registrar] 为 null），此值会被忽略。

### selections

no setter
此段落中正在进行的选区。

如果存在 [PlaceholderSpan] 中的选区，该选区不包含在内。

### softWrap

no setter
文本是否应在软换行处断行。

如果为 false，文本中的字形会被定位得如同拥有无限的水平空间。

如果 [softWrap] 为 false，[overflow] 和 [textAlign] 可能会产生意料之外的效果。

### strutStyle

no setter
{@macro flutter.painting.textPainter.strutStyle}

### strutStyle

该值可以为 null。

### text

no setter
要显示的文本。

### textAlign

no setter
文本应如何水平对齐。

### textDirection

no setter
文本的方向性。

这决定了 [textAlign] 中 [TextAlign.start]、[TextAlign.end] 和 [TextAlign.justify] 取值的解释方式。

此值还用于消除双向文本渲染方式的歧义。例如，如果 [text] 是一段英文短语后跟一段希伯来文短语，在 [TextDirection.ltr] 语境下英文短语会在左侧、希伯来文短语在其右侧；而在 [TextDirection.rtl] 语境下，英文短语会在右侧、希伯来文短语在其左侧。

### textHeightBehavior

no setter
{@macro dart.ui.textHeightBehavior}

### textScaleFactor

no setter
已弃用。将在 Flutter 未来版本中移除。请改用 [textScaler]。

每个逻辑像素对应的字体像素数。

例如，如果文本缩放系数为 1.5，文本会比指定字号大 50%。

### textScaler

no setter
{@macro flutter.painting.textPainter.textScaler}

### textSize

no setter
返回布局后文本的尺寸。

如果文本发生溢出，或父级 [RenderObject] 提供的 [constraints] 强制布局尺寸超出给定 [text] 所需的尺寸，此值可能与 [size] 不同。

此值返回底层 [TextPainter] 的 [TextPainter.size]。

只有在 [layout] 之后才有效。

### textWidthBasis

no setter
{@macro flutter.painting.textPainter.textWidthBasis}

## 实例方法

### getBoxesForSelection

```dart
List<ui.TextBox> getBoxesForSelection(
  TextSelection selection, {
  ui.BoxHeightStyle boxHeightStyle = ui.BoxHeightStyle.tight,
  ui.BoxWidthStyle boxWidthStyle = ui.BoxWidthStyle.tight,
})
```

返回一组包围给定选区的矩形。

[boxHeightStyle] 和 [boxWidthStyle] 参数可用于选择 [TextBox] 的形状。这两个属性分别默认为 [ui.BoxHeightStyle.tight] 和 [ui.BoxWidthStyle.tight]。

如果 [RenderParagraph] 包含多个 [InlineSpan] 或双向文本，给定的选区可能对应多个矩形，因为逻辑上连续的文本在视觉上未必连续。

只有在 [layout] 之后才有效。

另请参阅：

- [TextPainter.getBoxesForSelection]，TextPainter 中获取等效矩形的方法。

### getFullHeightForCaret

```dart
double getFullHeightForCaret(TextPosition position)
```

{@macro flutter.painting.textPainter.getFullHeightForCaret}

只有在 [layout] 之后才有效。

### getOffsetForCaret

```dart
Offset getOffsetForCaret(TextPosition position, Rect caretPrototype)
```

返回绘制光标所使用的偏移量。

只有在 [layout] 之后才有效。

### getPositionForOffset

```dart
TextPosition getPositionForOffset(Offset offset)
```

返回给定像素偏移量在文本中对应的位置。

只有在 [layout] 之后才有效。

### getWordBoundary

```dart
TextRange getWordBoundary(TextPosition position)
```

返回给定偏移量处单词的文本范围。不属于单词一部分的字符，例如空格、符号和标点，其两侧都存在单词边界。在这种情况下，此方法会返回一个包含给定文本位置的文本范围。

单词边界的更精确定义参见 Unicode 标准附件 #29 <http://www.unicode.org/reports/tr29/#Word_Boundaries>。

只有在 [layout] 之后才有效。

### selectableBelongsToParagraph

```dart
bool selectableBelongsToParagraph(Selectable selectable)
```

判断给定的 [Selectable] 是否由此 [RenderParagraph] 创建。

[RenderParagraph] 会将其文本拆分为多个由 [PlaceholderSpan] 或 [WidgetSpan] 分隔的 [Selectable]。
