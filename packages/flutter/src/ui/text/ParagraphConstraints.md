---
title: ParagraphConstraints
slug: ParagraphConstraints-class
---

Layout constraints for [Paragraph] objects.

Instances of this class are typically used with [Paragraph.layout].

The only constraint that can be specified is the [width]. See the discussion at [width] for more details.

## 构造函数

### new

```dart
const ParagraphConstraints({required double width})
```

Creates constraints for laying out a paragraph.

The [width] argument must not be null.

## 实例属性

### width
The width the paragraph should use whey computing the positions of glyphs.

If possible, the paragraph will select a soft line break prior to reaching this width. If no soft line break is available, the paragraph will select a hard line break prior to reaching this width. If that would force a line break without any characters having been placed (i.e. if the next character to be laid out does not fit within the given width constraint) then the next character is allowed to overflow the width constraint and a forced line break is placed after it (even if an explicit line break follows).

The width influences how ellipses are applied. See the discussion at [ParagraphStyle.new] for more details.

This width is also used to position glyphs according to the [TextAlign] alignment described in the [ParagraphStyle] used when building the [Paragraph] with a [ParagraphBuilder].

