---
title: PlaceholderAlignment
slug: PlaceholderAlignment-enum
---

Where to vertically align the placeholder relative to the surrounding text.

Used by [ParagraphBuilder.addPlaceholder].

## 枚举值

### baseline
Match the baseline of the placeholder with the baseline.

The [TextBaseline] to use must be specified and non-null when using this alignment mode.

### aboveBaseline
Align the bottom edge of the placeholder with the baseline such that the placeholder sits on top of the baseline.

The [TextBaseline] to use must be specified and non-null when using this alignment mode.

### belowBaseline
Align the top edge of the placeholder with the baseline specified such that the placeholder hangs below the baseline.

The [TextBaseline] to use must be specified and non-null when using this alignment mode.

### top
Align the top edge of the placeholder with the top edge of the text.

When the placeholder is very tall, the extra space will hang from the top and extend through the bottom of the line.

### bottom
Align the bottom edge of the placeholder with the bottom edge of the text.

When the placeholder is very tall, the extra space will rise from the bottom and extend through the top of the line.

### middle
Align the middle of the placeholder with the middle of the text.

When the placeholder is very tall, the extra space will grow equally from the top and bottom of the line.

