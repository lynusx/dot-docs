---
title: GlyphInfo
slug: GlyphInfo-class
---

The measurements of a character (or a sequence of visually connected characters) within a paragraph.

See also:

- [Paragraph.getGlyphInfoAt], which finds the [GlyphInfo] associated with a code unit in the text.
- [Paragraph.getClosestGlyphInfoForOffset], which finds the [GlyphInfo] of the glyph(s) onscreen that's closest to the given [Offset].

## 构造函数

### new

```dart
GlyphInfo(
  Rect graphemeClusterLayoutBounds,
  TextRange graphemeClusterCodeUnitRange,
  TextDirection writingDirection,
)
```

Creates a [GlyphInfo] with the specified values.

## 实例属性

### graphemeClusterCodeUnitRange
The UTF-16 range of the associated character in the text.

### graphemeClusterLayoutBounds
The layout bounding rect of the associated character, in the paragraph's coordinates.

This is **not** a tight bounding box that encloses the character's outline. The vertical extent reported is derived from the font metrics (instead of glyph metrics), and the horizontal extent is the horizontal advance of the character.

### writingDirection
The writing direction within the [GlyphInfo].

