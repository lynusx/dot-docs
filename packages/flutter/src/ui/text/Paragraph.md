---
title: Paragraph
slug: Paragraph-class
---

A paragraph of text.

A paragraph retains the size and position of each glyph in the text and can be efficiently resized and painted.

To create a [Paragraph] object, use a [ParagraphBuilder].

Paragraphs can be displayed on a [Canvas] using the [Canvas.drawParagraph] method.

## 实例属性

### alphabeticBaseline
no setter
The distance from the top of the paragraph to the alphabetic baseline of the first line, in logical pixels.

### debugDisposed
no setter
Whether this reference to the underlying picture is [dispose]d.

This only returns a valid value if asserts are enabled, and must not be used otherwise.

### didExceedMaxLines
no setter
True if there is more vertical content, but the text was truncated, either because we reached `maxLines` lines of text or because the `maxLines` was null, `ellipsis` was not null, and one of the lines exceeded the width constraint.

See the discussion of the `maxLines` and `ellipsis` arguments at [ParagraphStyle.new].

### height
no setter
The amount of vertical space this paragraph occupies.

Valid only after [layout] has been called.

### ideographicBaseline
no setter
The distance from the top of the paragraph to the ideographic baseline of the first line, in logical pixels.

### longestLine
no setter
The distance from the left edge of the leftmost glyph to the right edge of the rightmost glyph in the paragraph.

Valid only after [layout] has been called.

### maxIntrinsicWidth
no setter
Returns the smallest width beyond which increasing the width never decreases the height.

Valid only after [layout] has been called.

### minIntrinsicWidth
no setter
The minimum width that this paragraph could be without failing to paint its contents within itself.

Valid only after [layout] has been called.

### numberOfLines
no setter
The total number of visible lines in the paragraph.

Returns a non-negative number. If `maxLines` is non-null, the value of [numberOfLines] never exceeds `maxLines`.

### width
no setter
The amount of horizontal space this paragraph occupies.

Valid only after [layout] has been called.

## 实例方法

### computeLineMetrics

```dart
List<LineMetrics> computeLineMetrics()
```

Returns the full list of [LineMetrics] that describe in detail the various metrics of each laid out line.

Not valid until after layout.

This can potentially return a large amount of data, so it is not recommended to repeatedly call this. Instead, cache the results.

### dispose

```dart
void dispose()
```

Release the resources used by this object. The object is no longer usable after this method is called.

### getBoxesForPlaceholders

```dart
List<TextBox> getBoxesForPlaceholders()
```

Returns a list of text boxes that enclose all placeholders in the paragraph.

The order of the boxes are in the same order as passed in through [ParagraphBuilder.addPlaceholder].

Coordinates of the [TextBox] are relative to the upper-left corner of the paragraph, where positive y values indicate down.

### getBoxesForRange

```dart
List<TextBox> getBoxesForRange(
  int start,
  int end, {
  BoxHeightStyle boxHeightStyle = BoxHeightStyle.tight,
  BoxWidthStyle boxWidthStyle = BoxWidthStyle.tight,
})
```

Returns a list of text boxes that enclose the given text range.

The [boxHeightStyle] and [boxWidthStyle] parameters allow customization of how the boxes are bound vertically and horizontally. Both style parameters default to the tight option, which will provide close-fitting boxes and will not account for any line spacing.

Coordinates of the TextBox are relative to the upper-left corner of the paragraph, where positive y values indicate down.

The [boxHeightStyle] and [boxWidthStyle] parameters must not be null.

See [BoxHeightStyle] and [BoxWidthStyle] for full descriptions of each option.

### getClosestGlyphInfoForOffset

```dart
GlyphInfo? getClosestGlyphInfoForOffset(Offset offset)
```

Returns the [GlyphInfo] of the glyph closest to the given `offset` in the paragraph coordinate system, or null if if the text is empty, or is entirely clipped or ellipsized away.

This method first finds the line closest to `offset.dy`, and then returns the [GlyphInfo] of the closest glyph(s) within that line.

### getGlyphInfoAt

```dart
GlyphInfo? getGlyphInfoAt(int codeUnitOffset)
```

Returns the [GlyphInfo] located at the given UTF-16 `codeUnitOffset` in the paragraph, or null if the given `codeUnitOffset` is out of the visible lines or is ellipsized.

### getLineBoundary

```dart
TextRange getLineBoundary(TextPosition position)
```

Returns the [TextRange] of the line at the given [TextPosition].

The newline (if any) is returned as part of the range.

Not valid until after layout.

This can potentially be expensive, since it needs to compute the line metrics, so use it sparingly.

### getLineMetricsAt

```dart
LineMetrics? getLineMetricsAt(int lineNumber)
```

Returns the [LineMetrics] for the line at `lineNumber`, or null if the given `lineNumber` is greater than or equal to [numberOfLines].

### getLineNumberAt

```dart
int? getLineNumberAt(int codeUnitOffset)
```

Returns the line number of the line that contains the code unit that `codeUnitOffset` points to.

This method returns null if the given `codeUnitOffset` is out of bounds, or is logically after the last visible codepoint. This includes the case where its codepoint belongs to a visible line, but the text layout library replaced it with an ellipsis.

If the target code unit points to a control character that introduces mandatory line breaks (most notably the line feed character `LF`, typically represented in strings as the escape sequence "\n"), to conform to [the unicode rules](https://unicode.org/reports/tr14/#LB4), the control character itself is always considered to be at the end of "current" line rather than the beginning of the new line.

### getPositionForOffset

```dart
TextPosition getPositionForOffset(Offset offset)
```

Returns the text position closest to the given offset.

This method always returns a [TextPosition] for any given [offset], even when the [offset] is not close to any text, or when the paragraph is empty. This is useful for determining the text to select when the user drags the text selection handle.

See also:

- [getClosestGlyphInfoForOffset], which returns more information about the closest character to an [Offset].

### getWordBoundary

```dart
TextRange getWordBoundary(TextPosition position)
```

Returns the [TextRange] of the word at the given [TextPosition].

Characters not part of a word, such as spaces, symbols, and punctuation, have word breaks on both sides. In such cases, this method will return (offset, offset+1). Word boundaries are defined more precisely in Unicode Standard Annex #29 http://www.unicode.org/reports/tr29/#Word_Boundaries

The [TextPosition] is treated as caret position, its [TextPosition.affinity] is used to determine which character this position points to. For example, the word boundary at `TextPosition(offset: 5, affinity: TextPosition.upstream)` of the `string = 'Hello word'` will return range (0, 5) because the position points to the character 'o' instead of the space.

### layout

```dart
void layout(ParagraphConstraints constraints)
```

Computes the size and position of each glyph in the paragraph.

The [ParagraphConstraints] control how wide the text is allowed to be.

