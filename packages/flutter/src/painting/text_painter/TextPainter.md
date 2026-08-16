---
title: TextPainter
slug: TextPainter-class
---

用于将 [TextSpan] 树绘制到 [Canvas] 上的对象。

要使用 [TextPainter]，请按以下步骤操作：

1. 创建一个 [TextSpan] 树，并将其传入 [TextPainter] 的构造函数。

2. 调用 [layout] 以准备段落。

3. 根据需要多次调用 [paint] 来绘制段落。

4. 当不再需要访问该对象时，调用 [dispose] 以释放原生资源。对于重复使用并存储在 [State] 或 [RenderObject] 上的 [TextPainter] 对象，应在 [State.dispose]、[RenderObject.dispose] 或类似方法中调用 [dispose]。对于仅临时使用的 [TextPainter] 对象，在最后一次调用其方法或属性后立即释放该对象是安全的。

如果绘制文本所在区域的宽度发生变化，请返回步骤 2；如果要绘制的文本发生变化，请返回步骤 1。

在非 Web 平台上，默认文本样式颜色为白色；在 Web 平台上则为黑色。如果需要跨平台开发，应始终显式设置文本颜色。

## 构造函数

### new

```dart
TextPainter({
  InlineSpan? text,
  TextAlign textAlign = TextAlign.start,
  TextDirection? textDirection,
  @Deprecated(
    'Use textScaler instead. '
    'Use of textScaleFactor was deprecated in preparation for the upcoming nonlinear text scaling support. '
    'This feature was deprecated after v3.12.0-2.0.pre.',
  )
  double textScaleFactor = 1.0,
  TextScaler textScaler = const _UnspecifiedTextScaler(),
  int? maxLines,
  String? ellipsis,
  Locale? locale,
  StrutStyle? strutStyle,
  TextWidthBasis textWidthBasis = TextWidthBasis.parent,
  TextHeightBehavior? textHeightBehavior,
})
```

创建一个用于绘制给定文本的 text painter（文本绘制器）。

`text` 和 `textDirection` 参数是可选的，但在调用 [layout] 之前，[text] 和 [textDirection] 必须为非空。

[maxLines] 属性如果非空，则必须大于 0。

## 静态方法

### computeMaxIntrinsicWidth

```dart
double computeMaxIntrinsicWidth({
  required InlineSpan text,
  required TextDirection textDirection,
  TextAlign textAlign = TextAlign.start,
  @Deprecated(
    'Use textScaler instead. '
    'Use of textScaleFactor was deprecated in preparation for the upcoming nonlinear text scaling support. '
    'This feature was deprecated after v3.12.0-2.0.pre.',
  )
  double textScaleFactor = 1.0,
  TextScaler textScaler = TextScaler.noScaling,
  int? maxLines,
  String? ellipsis,
  Locale? locale,
  StrutStyle? strutStyle,
  TextWidthBasis textWidthBasis = TextWidthBasis.parent,
  TextHeightBehavior? textHeightBehavior,
  double minWidth = 0.0,
  double maxWidth = double.infinity,
})
```

计算已配置的 [TextPainter] 的最大固有宽度。

这是一个便捷方法，它使用提供的参数创建一个 text painter，并使用提供的 [minWidth] 和 [maxWidth] 对其进行布局，然后返回其 [TextPainter.maxIntrinsicWidth]，同时确保释放底层资源。此操作开销较大，只要能够保留该 [TextPainter] 用于绘制文本或获取其他信息，就应尽量避免使用此操作。

### computeWidth

```dart
double computeWidth({
  required InlineSpan text,
  required TextDirection textDirection,
  TextAlign textAlign = TextAlign.start,
  @Deprecated(
    'Use textScaler instead. '
    'Use of textScaleFactor was deprecated in preparation for the upcoming nonlinear text scaling support. '
    'This feature was deprecated after v3.12.0-2.0.pre.',
  )
  double textScaleFactor = 1.0,
  TextScaler textScaler = TextScaler.noScaling,
  int? maxLines,
  String? ellipsis,
  Locale? locale,
  StrutStyle? strutStyle,
  TextWidthBasis textWidthBasis = TextWidthBasis.parent,
  TextHeightBehavior? textHeightBehavior,
  double minWidth = 0.0,
  double maxWidth = double.infinity,
})
```

计算已配置的 [TextPainter] 的宽度。

这是一个便捷方法，它使用提供的参数创建一个 text painter，并使用提供的 [minWidth] 和 [maxWidth] 对其进行布局，然后返回其 [TextPainter.width]，同时确保释放底层资源。此操作开销较大，只要能够保留该 [TextPainter] 用于绘制文本或获取其他信息，就应尽量避免使用此操作。

### isHighSurrogate

```dart
bool isHighSurrogate(int value)
```

当给定值是有效的 UTF-16 高（第一个）代理项时返回 true。该值必须是一个 UTF-16 码元，即必须处于 0x0000-0xFFFF 范围内。

另请参阅：

- https://en.wikipedia.org/wiki/UTF-16#Code_points_from_U+010000_to_U+10FFFF
- [isLowSurrogate]，用于检查低（第二个）代理项的相同情况。

### isLowSurrogate

```dart
bool isLowSurrogate(int value)
```

当给定值是有效的 UTF-16 低（第二个）代理项时返回 true。该值必须是一个 UTF-16 码元，即必须处于 0x0000-0xFFFF 范围内。

另请参阅：

- https://en.wikipedia.org/wiki/UTF-16#Code_points_from_U+010000_to_U+10FFFF
- [isHighSurrogate]，用于检查高（第一个）代理项的相同情况。

## 实例属性

### debugDisposed

无 setter
此对象是否已被释放。

仅在启用 assert（断言）时使用。

### debugPaintTextLayoutBoxes

使段落绘制文本的布局框。

{@template flutter.painting.textPainter.debugPaintTextLayoutBoxes}
每个绘制出的框都展示了其所包含的文本对整体文本布局的贡献。例如，对于禁用了 [StrutStyle] 的段落，某一行的行高就是覆盖该行所有文本框所需的最小垂直范围。

通常只有具有非零水平前进量的字符才会生成这些框。仅由换行符组成的行不会绘制任何框。
{@endtemplate}

[paint] 方法仅在调试模式下读取此标志。

### didExceedMaxLines

无 setter
是否有任何文本被截断或省略。

如果 [maxLines] 不为空，那么当需要绘制的行数超过给定的 [maxLines] 时，此值为 true，表示输出中至少省略了一行；否则为 false。

如果 [maxLines] 为空，那么当 [ellipsis] 不是空字符串，且存在一行超出了传给 [layout] 的 `maxWidth` 参数时，此值为 true；否则为 false。

仅在调用 [layout] 之后才有效。

### ellipsis

无 setter
用于省略溢出文本的字符串。将其设置为非空字符串后，如果文本无法在指定的最大宽度内完整显示，剩余文本将被替换为该字符串。

具体来说：如果 [maxLines] 非空且被 [maxLines] 截断的那一行的前一行超出了宽度限制，省略号会应用于该行；如果 [maxLines] 为空，省略号则应用于第一个超出宽度限制的行。这里的宽度限制指传给 [layout] 的 `maxWidth`。

设置此属性后，必须在下一次调用 [paint] 之前调用 [layout]。

系统的上层（例如 [Text] 组件）使用 [TextOverflow] 枚举来表示溢出效果。[TextOverflow.ellipsis] 取值对应于将此属性设置为 U+2026 HORIZONTAL ELLIPSIS（水平省略号，…）。

### height

无 setter
绘制此文本所需的垂直空间。

仅在调用 [layout] 之后才有效。

### inlinePlaceholderBoxes

无 setter
一个有序的 [TextBox] 列表，界定了段落中各占位符的位置。

每个框对应 [InlineSpan] 树中按定义顺序排列的一个 [PlaceholderSpan]。

### locale

无 setter
用于选择特定地区字形的区域设置。

### maxIntrinsicWidth

无 setter
增加文本宽度不再能减小其高度时所对应的宽度。

仅在调用 [layout] 之后才有效。

### maxLines

无 setter
文本可跨越的最大行数（可选），超出时会自动换行。

如果文本超出给定的行数，会被截断，后续行将被丢弃。

设置此属性后，必须在下一次调用 [paint] 之前调用 [layout]。

### maxLines

该值可以为 null。如果不为 null，则必须大于 0。

### minIntrinsicWidth

无 setter
减小文本宽度就会导致其无法在边界内完整绘制自身时所对应的宽度。

仅在调用 [layout] 之后才有效。

### plainText

无 setter
返回要绘制文本的纯文本版本。

此方法使用 [InlineSpan.toPlainText] 获取树中所有节点的完整内容。

### preferredLineHeight

无 setter
[text] 中一个空格的高度，以逻辑像素为单位。

并非 [text] 中每一行文本都具有这个高度，但此高度是 [text] 中文本的"典型"高度，可用于相对典型行高来设置其他对象的尺寸。

获取此值不需要调用 [layout]。

[text] 属性的样式用于确定影响 [preferredLineHeight] 的字体设置。如果 [text] 为空，或未指定任何样式，则会使用默认的 [TextStyle] 值（10 像素的无衬线字体）。

### size

无 setter
绘制此文本所需的空间大小。

仅在调用 [layout] 之后才有效。

### strutStyle

无 setter
{@template flutter.painting.textPainter.strutStyle}
要使用的 strut 样式。strut 样式定义了 strut（支柱），用于设置最小垂直布局度量。

省略此属性或将其设为 null，会禁用 strut。

省略 [StrutStyle] 的任何属性或将其设为 null，都会使用默认值。强烈建议至少指定 [StrutStyle.fontSize]。

详情请参阅 [StrutStyle]。
{@endtemplate}

### text

无 setter
要绘制的（可能带样式的）文本。

设置此属性后，必须在下一次调用 [paint] 之前调用 [layout]。在调用 [layout] 之前，此属性和 [textDirection] 都必须非空。

此处提供的 [InlineSpan] 是一棵树的形式，可能包含多个 [TextSpan] 和 [WidgetSpan] 实例。要获取此 [TextPainter] 内容的纯文本表示，请使用 [plainText]。

### textAlign

无 setter
文本应如何进行水平对齐。

设置此属性后，必须在下一次调用 [paint] 之前调用 [layout]。

[textAlign] 属性默认值为 [TextAlign.start]。

### textDirection

无 setter
文本的默认方向性。

此属性控制 [textAlign] 的 [TextAlign.start]、[TextAlign.end] 和 [TextAlign.justify] 取值如何被解析。

此属性还用于消除双向文本渲染方式的歧义。例如，如果 [text] 是一段英文短语后跟一段希伯来语短语，在 [TextDirection.ltr] 上下文中，英文短语会在左侧，希伯来语短语在其右侧；而在 [TextDirection.rtl] 上下文中，英文短语会在右侧，希伯来语短语在其左侧。

设置此属性后，必须在下一次调用 [paint] 之前调用 [layout]。

在调用 [layout] 之前，此属性和 [text] 都必须非空。

### textHeightBehavior

无 setter
{@macro dart.ui.textHeightBehavior}

### textScaleFactor

无 setter
已弃用。将在 Flutter 未来版本中移除。请改用 [textScaler]。

每个逻辑像素对应的字体像素数。

例如，如果文本缩放系数为 1.5，文本将比指定字体大小大 50%。

设置此属性后，必须在下一次调用 [paint] 之前调用 [layout]。

### textScaler

无 setter
{@template flutter.painting.textPainter.textScaler}
布局和渲染文本时所使用的字体缩放策略。

该值通常来自 [MediaQuery.textScalerOf]，一般反映平台无障碍设置中用户指定的文本缩放值。文本的 [TextStyle.fontSize] 会在文本布局和渲染之前由 [TextScaler] 进行调整。
{@endtemplate}

由于 [textScaler] 会影响文本布局，因此在其发生变化后必须调用 [layout] 方法。

### textWidthBasis

无 setter
{@template flutter.painting.textPainter.textWidthBasis}
定义如何测量渲染文本的宽度。
{@endtemplate}

### width

无 setter
绘制此文本所需的水平空间。

仅在调用 [layout] 之后才有效。

### wordBoundaries

无 setter
{@template flutter.painting.TextPainter.wordBoundaries}
返回一个 [TextBoundary]，可用于对当前 [text] 执行单词边界分析。

此 [TextBoundary] 使用 [Unicode Standard Annex #29](http://www.unicode.org/reports/tr29/#Word_Boundaries) 中定义的单词边界规则。
{@endtemplate}

目前，单词边界分析只能在调用 [layout] 之后执行。

## 实例方法

### computeDistanceToActualBaseline

```dart
double computeDistanceToActualBaseline(TextBaseline baseline)
```

返回从文本顶部到给定类型的第一条基线之间的距离。

仅在调用 [layout] 之后才有效。

### computeLineMetrics

```dart
List<ui.LineMetrics> computeLineMetrics()
```

返回完整的 [LineMetrics] 列表，详细描述了每一行布局后的各项度量。

[LineMetrics] 列表按其所代表行的顺序排列，例如第一行位于索引 0 处。

[LineMetrics] 包含了整行的上行高度、下行高度、基线和宽度等度量信息，可用于将其他组件与某一特定行对齐。

仅在调用 [layout] 之后才有效。

### dispose

```dart
void dispose()
```

释放与此 painter 关联的资源。

释放后，此 painter 将不可再用。

### getBoxesForSelection

```dart
List<TextBox> getBoxesForSelection(
  TextSelection selection, {
  ui.BoxHeightStyle boxHeightStyle = ui.BoxHeightStyle.tight,
  ui.BoxWidthStyle boxWidthStyle = ui.BoxWidthStyle.tight,
})
```

返回界定给定选区的矩形列表。

[selection] 必须是一个有效的范围（即 [TextSelection.isValid] 为 true）。

[boxHeightStyle] 和 [boxWidthStyle] 参数可用于选择 [TextBox] 的形状，二者分别默认为 [ui.BoxHeightStyle.tight] 和 [ui.BoxWidthStyle.tight]。

如果此 text painter 包含双向文本，由于逻辑上连续的文本在视觉上可能并不连续，给定的选区可能会对应多个矩形。

开头或结尾的换行符会由零宽度的 `TextBox` 表示。

此方法只返回完全被给定 `selection` 包含的字形对应的 `TextBox`：如果一个多码元字形只有部分码元位于 `selection` 内，该字形将被排除在外。

### getClosestGlyphForOffset

```dart
ui.GlyphInfo? getClosestGlyphForOffset(Offset offset)
```

返回在段落坐标系中最接近给定 `offset` 的字形的 [GlyphInfo]；如果文本为空，或者整段文本都被裁剪或省略掉了，则返回 null。

此方法首先查找最接近 `offset.dy` 的行，然后返回该行内最接近的字形对应的 [GlyphInfo]。

### getFullHeightForCaret

```dart
double getFullHeightForCaret(
  TextPosition position,
  Rect caretPrototype,
)
```

{@template flutter.painting.textPainter.getFullHeightForCaret}
返回给定 `position` 处字形受 strut 约束后的高度。
{@endtemplate}

仅在调用 [layout] 之后才有效。

### getLineBoundary

```dart
TextRange getLineBoundary(TextPosition position)
```

返回给定偏移量所在行的文本范围。

换行符（如果有的话）不会作为该范围的一部分返回。

### getOffsetAfter

```dart
int? getOffsetAfter(int offset)
```

返回 `offset` 之后可放置输入光标的最近偏移量。

### getOffsetBefore

```dart
int? getOffsetBefore(int offset)
```

返回 `offset` 之前可放置输入光标的最近偏移量。

### getOffsetForCaret

```dart
Offset getOffsetForCaret(TextPosition position, Rect caretPrototype)
```

返回绘制光标所在的偏移量。

仅在调用 [layout] 之后才有效。

### getPositionForOffset

```dart
TextPosition getPositionForOffset(Offset offset)
```

返回给定像素偏移量在文本中最接近的位置。

### getWordBoundary

```dart
TextRange getWordBoundary(TextPosition position)
```

{@template flutter.painting.TextPainter.getWordBoundary}
返回给定偏移量处单词的文本范围。不属于单词的字符（例如空格、符号和标点）两侧都存在单词边界。在这种情况下，此方法会返回一个包含给定文本位置的文本范围。

单词边界的更精确定义参见 Unicode Standard Annex #29 <http://www.unicode.org/reports/tr29/#Word_Boundaries>。
{@endtemplate}

### layout

```dart
void layout({
  double minWidth = 0.0,
  double maxWidth = double.infinity,
})
```

计算用于绘制文本的字形的视觉位置。

在保持大于等于 `minWidth` 且小于等于 `maxWidth` 的前提下，文本布局的宽度会尽可能接近其最大固有宽度（如果 [textWidthBasis] 设置为 [TextWidthBasis.parent]，则为其最长行的宽度）。

调用此方法之前，[text] 和 [textDirection] 属性必须非空。

### markNeedsLayout

```dart
void markNeedsLayout()
```

将此 text painter 的布局信息标记为脏数据，并移除已缓存的信息。

在引擎布局发生变化时，使用此方法通知 text painter 重新布局。在大多数情况下，框架中更新 text painter 属性时会自动调用此方法。

### paint

```dart
void paint(Canvas canvas, Offset offset)
```

在给定的 canvas 上，于给定偏移量处绘制文本。

仅在调用 [layout] 之后才有效。

如果看不到正在绘制的文本，请检查文本颜色是否与所绘制的背景颜色冲突。默认文本颜色为白色（与默认的黑色背景颜色形成对比），因此如果在编写一个背景为白色的应用，文本默认将不可见。

要设置文本样式，请在创建传给 [TextPainter] 构造函数或 [text] 属性的 [TextSpan] 时指定一个 [TextStyle]。

### setPlaceholderDimensions

```dart
void setPlaceholderDimensions(List<PlaceholderDimensions>? value)
```

设置 [text] 中每个占位符的尺寸。

提供的 [PlaceholderDimensions] 数量应与文本中 [PlaceholderSpan] 的数量相同。传入空列表或 null 作为 `value` 不会产生任何效果。

如果在未设置占位符尺寸的情况下尝试调用 [layout]，占位符将在文本布局中被忽略，且不会返回有效的 [inlinePlaceholderBoxes]。
