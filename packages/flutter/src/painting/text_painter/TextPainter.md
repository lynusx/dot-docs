---
title: TextPainter
slug: TextPainter-class
---

An object that paints a [TextSpan] tree into a [Canvas].

To use a [TextPainter], follow these steps:

1. Create a [TextSpan] tree and pass it to the [TextPainter] constructor.

2. Call [layout] to prepare the paragraph.

3. Call [paint] as often as desired to paint the paragraph.

4. Call [dispose] when the object will no longer be accessed to release native resources. For [TextPainter] objects that are used repeatedly and stored on a [State] or [RenderObject], call [dispose] from [State.dispose] or [RenderObject.dispose] or similar. For [TextPainter] objects that are only used ephemerally, it is safe to immediately dispose them after the last call to methods or properties on the object.

If the width of the area into which the text is being painted changes, return to step 2. If the text to be painted changes, return to step 1.

The default text style color is white on non-web platforms and black on the web. If developing across both platforms, always set the text color explicitly.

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

Creates a text painter that paints the given text.

The `text` and `textDirection` arguments are optional but [text] and [textDirection] must be non-null before calling [layout].

The [maxLines] property, if non-null, must be greater than zero.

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

Computes the max intrinsic width of a configured [TextPainter].

This is a convenience method that creates a text painter with the supplied parameters, lays it out with the supplied [minWidth] and [maxWidth], and returns its [TextPainter.maxIntrinsicWidth] making sure to dispose the underlying resources. Doing this operation is expensive and should be avoided whenever it is possible to preserve the [TextPainter] to paint the text or get other information about it.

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

Computes the width of a configured [TextPainter].

This is a convenience method that creates a text painter with the supplied parameters, lays it out with the supplied [minWidth] and [maxWidth], and returns its [TextPainter.width] making sure to dispose the underlying resources. Doing this operation is expensive and should be avoided whenever it is possible to preserve the [TextPainter] to paint the text or get other information about it.

### isHighSurrogate

```dart
bool isHighSurrogate(int value)
```

Returns true iff the given value is a valid UTF-16 high (first) surrogate. The value must be a UTF-16 code unit, meaning it must be in the range 0x0000-0xFFFF.

See also:
- https://en.wikipedia.org/wiki/UTF-16#Code_points_from_U+010000_to_U+10FFFF
- [isLowSurrogate], which checks the same thing for low (second) surrogates.

### isLowSurrogate

```dart
bool isLowSurrogate(int value)
```

Returns true iff the given value is a valid UTF-16 low (second) surrogate. The value must be a UTF-16 code unit, meaning it must be in the range 0x0000-0xFFFF.

See also:
- https://en.wikipedia.org/wiki/UTF-16#Code_points_from_U+010000_to_U+10FFFF
- [isHighSurrogate], which checks the same thing for high (first) surrogates.

## 实例属性

### debugDisposed
no setter
Whether this object has been disposed or not.

Only for use when asserts are enabled.

### debugPaintTextLayoutBoxes
Causes the paragraph to paint the layout boxes of the text.

{@template flutter.painting.textPainter.debugPaintTextLayoutBoxes}
Each painted box illustrates how the encompassed text contributes to the overall text layout. For instance, for paragraphs whose [StrutStyle] is disabled, the line height of a line is the smallest vertical extent that covers all text boxes on that line.

Typically, only characters with a non-zero horizontal advance produce these boxes. No boxes will be painted for lines that only consist of a new line character.
{@endtemplate}

The [paint] method reads this flag only in debug mode.

### didExceedMaxLines
no setter
Whether any text was truncated or ellipsized.

If [maxLines] is not null, this is true if there were more lines to be drawn than the given [maxLines], and thus at least one line was omitted in the output; otherwise it is false.

If [maxLines] is null, this is true if [ellipsis] is not the empty string and there was a line that overflowed the `maxWidth` argument passed to [layout]; otherwise it is false.

Valid only after [layout] has been called.

### ellipsis
no setter
The string used to ellipsize overflowing text. Setting this to a non-empty string will cause this string to be substituted for the remaining text if the text can not fit within the specified maximum width.

Specifically, the ellipsis is applied to the last line before the line truncated by [maxLines], if [maxLines] is non-null and that line overflows the width constraint, or to the first line that is wider than the width constraint, if [maxLines] is null. The width constraint is the `maxWidth` passed to [layout].

After this is set, you must call [layout] before the next call to [paint].

The higher layers of the system, such as the [Text] widget, represent overflow effects using the [TextOverflow] enum. The [TextOverflow.ellipsis] value corresponds to setting this property to U+2026 HORIZONTAL ELLIPSIS (…).

### height
no setter
The vertical space required to paint this text.

Valid only after [layout] has been called.

### inlinePlaceholderBoxes
no setter
An ordered list of [TextBox]es that bound the positions of the placeholders in the paragraph.

Each box corresponds to a [PlaceholderSpan] in the order they were defined in the [InlineSpan] tree.

### locale
no setter
The locale used to select region-specific glyphs.

### maxIntrinsicWidth
no setter
The width at which increasing the width of the text no longer decreases the height.

Valid only after [layout] has been called.

### maxLines
no setter
An optional maximum number of lines for the text to span, wrapping if necessary.

If the text exceeds the given number of lines, it is truncated such that subsequent lines are dropped.

After this is set, you must call [layout] before the next call to [paint].

### maxLines
The value may be null. If it is not null, then it must be greater than zero.

### minIntrinsicWidth
no setter
The width at which decreasing the width of the text would prevent it from painting itself completely within its bounds.

Valid only after [layout] has been called.

### plainText
no setter
Returns a plain text version of the text to paint.

This uses [InlineSpan.toPlainText] to get the full contents of all nodes in the tree.

### preferredLineHeight
no setter
The height of a space in [text] in logical pixels.

Not every line of text in [text] will have this height, but this height is "typical" for text in [text] and useful for sizing other objects relative a typical line of text.

Obtaining this value does not require calling [layout].

The style of the [text] property is used to determine the font settings that contribute to the [preferredLineHeight]. If [text] is null or if it specifies no styles, the default [TextStyle] values are used (a 10 pixel sans-serif font).

### size
no setter
The amount of space required to paint this text.

Valid only after [layout] has been called.

### strutStyle
no setter
{@template flutter.painting.textPainter.strutStyle}
The strut style to use. Strut style defines the strut, which sets minimum vertical layout metrics.

Omitting or providing null will disable strut.

Omitting or providing null for any properties of [StrutStyle] will result in default values being used. It is highly recommended to at least specify a [StrutStyle.fontSize].

See [StrutStyle] for details.
{@endtemplate}

### text
no setter
The (potentially styled) text to paint.

After this is set, you must call [layout] before the next call to [paint]. This and [textDirection] must be non-null before you call [layout].

The [InlineSpan] this provides is in the form of a tree that may contain multiple instances of [TextSpan]s and [WidgetSpan]s. To obtain a plain text representation of the contents of this [TextPainter], use [plainText].

### textAlign
no setter
How the text should be aligned horizontally.

After this is set, you must call [layout] before the next call to [paint].

The [textAlign] property defaults to [TextAlign.start].

### textDirection
no setter
The default directionality of the text.

This controls how the [TextAlign.start], [TextAlign.end], and [TextAlign.justify] values of [textAlign] are resolved.

This is also used to disambiguate how to render bidirectional text. For example, if the [text] is an English phrase followed by a Hebrew phrase, in a [TextDirection.ltr] context the English phrase will be on the left and the Hebrew phrase to its right, while in a [TextDirection.rtl] context, the English phrase will be on the right and the Hebrew phrase on its left.

After this is set, you must call [layout] before the next call to [paint].

This and [text] must be non-null before you call [layout].

### textHeightBehavior
no setter
{@macro dart.ui.textHeightBehavior}

### textScaleFactor
no setter
Deprecated. Will be removed in a future version of Flutter. Use [textScaler] instead.

The number of font pixels for each logical pixel.

For example, if the text scale factor is 1.5, text will be 50% larger than the specified font size.

After this is set, you must call [layout] before the next call to [paint].

### textScaler
no setter
{@template flutter.painting.textPainter.textScaler}
The font scaling strategy to use when laying out and rendering the text.

The value usually comes from [MediaQuery.textScalerOf], which typically reflects the user-specified text scaling value in the platform's accessibility settings. The [TextStyle.fontSize] of the text will be adjusted by the [TextScaler] before the text is laid out and rendered.
{@endtemplate}

The [layout] method must be called after [textScaler] changes as it affects the text layout.

### textWidthBasis
no setter
{@template flutter.painting.textPainter.textWidthBasis}
Defines how to measure the width of the rendered text.
{@endtemplate}

### width
no setter
The horizontal space required to paint this text.

Valid only after [layout] has been called.

### wordBoundaries
no setter
{@template flutter.painting.TextPainter.wordBoundaries}
Returns a [TextBoundary] that can be used to perform word boundary analysis on the current [text].

This [TextBoundary] uses word boundary rules defined in [Unicode Standard Annex #29](http://www.unicode.org/reports/tr29/#Word_Boundaries).
{@endtemplate}

Currently word boundary analysis can only be performed after [layout] has been called.

## 实例方法

### computeDistanceToActualBaseline

```dart
double computeDistanceToActualBaseline(TextBaseline baseline)
```

Returns the distance from the top of the text to the first baseline of the given type.

Valid only after [layout] has been called.

### computeLineMetrics

```dart
List<ui.LineMetrics> computeLineMetrics()
```

Returns the full list of [LineMetrics] that describe in detail the various metrics of each laid out line.

The [LineMetrics] list is presented in the order of the lines they represent. For example, the first line is in the zeroth index.

[LineMetrics] contains measurements such as ascent, descent, baseline, and width for the line as a whole, and may be useful for aligning additional widgets to a particular line.

Valid only after [layout] has been called.

### dispose

```dart
void dispose()
```

Releases the resources associated with this painter.

After disposal this painter is unusable.

### getBoxesForSelection

```dart
List<TextBox> getBoxesForSelection(
  TextSelection selection, {
  ui.BoxHeightStyle boxHeightStyle = ui.BoxHeightStyle.tight,
  ui.BoxWidthStyle boxWidthStyle = ui.BoxWidthStyle.tight,
})
```

Returns a list of rects that bound the given selection.

The [selection] must be a valid range (with [TextSelection.isValid] true).

The [boxHeightStyle] and [boxWidthStyle] arguments may be used to select the shape of the [TextBox]s. These properties default to [ui.BoxHeightStyle.tight] and [ui.BoxWidthStyle.tight] respectively.

A given selection might have more than one rect if this text painter contains bidirectional text because logically contiguous text might not be visually contiguous.

Leading or trailing newline characters will be represented by zero-width `TextBox`es.

The method only returns `TextBox`es of glyphs that are entirely enclosed by the given `selection`: a multi-code-unit glyph will be excluded if only part of its code units are in `selection`.

### getClosestGlyphForOffset

```dart
ui.GlyphInfo? getClosestGlyphForOffset(Offset offset)
```

Returns the [GlyphInfo] of the glyph closest to the given `offset` in the paragraph coordinate system, or null if the text is empty, or is entirely clipped or ellipsized away.

This method first finds the line closest to `offset.dy`, and then returns the [GlyphInfo] of the closest glyph(s) within that line.

### getFullHeightForCaret

```dart
double getFullHeightForCaret(
  TextPosition position,
  Rect caretPrototype,
)
```

{@template flutter.painting.textPainter.getFullHeightForCaret}
Returns the strut bounded height of the glyph at the given `position`.
{@endtemplate}

Valid only after [layout] has been called.

### getLineBoundary

```dart
TextRange getLineBoundary(TextPosition position)
```

Returns the text range of the line at the given offset.

The newline (if any) is not returned as part of the range.

### getOffsetAfter

```dart
int? getOffsetAfter(int offset)
```

Returns the closest offset after `offset` at which the input cursor can be positioned.

### getOffsetBefore

```dart
int? getOffsetBefore(int offset)
```

Returns the closest offset before `offset` at which the input cursor can be positioned.

### getOffsetForCaret

```dart
Offset getOffsetForCaret(TextPosition position, Rect caretPrototype)
```

Returns the offset at which to paint the caret.

Valid only after [layout] has been called.

### getPositionForOffset

```dart
TextPosition getPositionForOffset(Offset offset)
```

Returns the closest position within the text for the given pixel offset.

### getWordBoundary

```dart
TextRange getWordBoundary(TextPosition position)
```

{@template flutter.painting.TextPainter.getWordBoundary}
Returns the text range of the word at the given offset. Characters not part of a word, such as spaces, symbols, and punctuation, have word breaks on both sides. In such cases, this method will return a text range that contains the given text position.

Word boundaries are defined more precisely in Unicode Standard Annex #29 <http://www.unicode.org/reports/tr29/#Word_Boundaries>.
{@endtemplate}

### layout

```dart
void layout({
  double minWidth = 0.0,
  double maxWidth = double.infinity,
})
```

Computes the visual position of the glyphs for painting the text.

The text will layout with a width that's as close to its max intrinsic width (or its longest line, if [textWidthBasis] is set to [TextWidthBasis.parent]) as possible while still being greater than or equal to `minWidth` and less than or equal to `maxWidth`.

The [text] and [textDirection] properties must be non-null before this is called.

### markNeedsLayout

```dart
void markNeedsLayout()
```

Marks this text painter's layout information as dirty and removes cached information.

Uses this method to notify text painter to relayout in the case of layout changes in engine. In most cases, updating text painter properties in framework will automatically invoke this method.

### paint

```dart
void paint(Canvas canvas, Offset offset)
```

Paints the text onto the given canvas at the given offset.

Valid only after [layout] has been called.

If you cannot see the text being painted, check that your text color does not conflict with the background on which you are drawing. The default text color is white (to contrast with the default black background color), so if you are writing an application with a white background, the text will not be visible by default.

To set the text style, specify a [TextStyle] when creating the [TextSpan] that you pass to the [TextPainter] constructor or to the [text] property.

### setPlaceholderDimensions

```dart
void setPlaceholderDimensions(List<PlaceholderDimensions>? value)
```

Sets the dimensions of each placeholder in [text].

The number of [PlaceholderDimensions] provided should be the same as the number of [PlaceholderSpan]s in text. Passing in an empty or null `value` will do nothing.

If [layout] is attempted without setting the placeholder dimensions, the placeholders will be ignored in the text layout and no valid [inlinePlaceholderBoxes] will be returned.

