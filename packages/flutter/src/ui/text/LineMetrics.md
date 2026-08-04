---
title: LineMetrics
slug: LineMetrics-class
---

[LineMetrics] stores the measurements and statistics of a single line in the paragraph.

The measurements here are for the line as a whole, and represent the maximum extent of the line instead of per-run or per-glyph metrics. For more detailed metrics, see [TextBox] and [Paragraph.getBoxesForRange].

[LineMetrics] should be obtained directly from the [Paragraph.computeLineMetrics] method.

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

Creates a [LineMetrics] object with only the specified values.

## 实例属性

### ascent
The rise from the [baseline] as calculated from the font and style for this line.

This is the final computed ascent and can be impacted by the strut, height, scaling, as well as outlying runs that are very tall.

The [ascent] is provided as a positive value, even though it is typically defined in fonts as negative. This is to ensure the signage of operations with these metrics directly reflects the intended signage of the value. For example, the y coordinate of the top edge of the line is `baseline - ascent`.

### baseline
The y coordinate of the baseline for this line from the top of the paragraph.

The bottom edge of the paragraph up to and including this line may be obtained through `baseline + descent`.

### descent
The drop from the [baseline] as calculated from the font and style for this line.

This is the final computed ascent and can be impacted by the strut, height, scaling, as well as outlying runs that are very tall.

The y coordinate of the bottom edge of the line is `baseline + descent`.

### hardBreak
True if this line ends with an explicit line break (e.g. '\n') or is the end of the paragraph. False otherwise.

### height
Total height of the line from the top edge to the bottom edge.

This is equivalent to `round(ascent + descent)`. This value is provided separately due to rounding causing sub-pixel differences from the unrounded values.

### left
The x coordinate of left edge of the line.

The right edge can be obtained with `left + width`.

### lineNumber
The number of this line in the overall paragraph, with the first line being index zero.

For example, the first line is line 0, second line is line 1.

### unscaledAscent
The rise from the [baseline] as calculated from the font and style for this line ignoring the [TextStyle.height].

The [unscaledAscent] is provided as a positive value, even though it is typically defined in fonts as negative. This is to ensure the signage of operations with these metrics directly reflects the intended signage of the value.

### width
Width of the line from the left edge of the leftmost glyph to the right edge of the rightmost glyph.

This is not the same as the width of the pargraph.

See also:

- [Paragraph.width], the max width passed in during layout.
- [Paragraph.longestLine], the width of the longest line in the paragraph.

