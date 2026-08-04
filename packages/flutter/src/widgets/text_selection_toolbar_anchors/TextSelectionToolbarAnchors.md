---
title: TextSelectionToolbarAnchors
slug: TextSelectionToolbarAnchors-class
---

The position information for a text selection toolbar.

Typically, a menu will attempt to position itself at [primaryAnchor], and if that's not possible, then it will use [secondaryAnchor] instead, if it exists.

See also:

- [AdaptiveTextSelectionToolbar.anchors], which is of this type.

## 构造函数

### new

```dart
const TextSelectionToolbarAnchors({
  required Offset primaryAnchor,
  Offset? secondaryAnchor,
})
```

Creates an instance of [TextSelectionToolbarAnchors] directly from the anchor points.

### fromSelection

```dart
TextSelectionToolbarAnchors.fromSelection({
  required RenderBox renderBox,
  required double startGlyphHeight,
  required double endGlyphHeight,
  required List<TextSelectionPoint> selectionEndpoints,
})
```

Creates an instance of [TextSelectionToolbarAnchors] for some selection.

## 静态方法

### getSelectionRect

```dart
Rect getSelectionRect(
  RenderBox renderBox,
  double startGlyphHeight,
  double endGlyphHeight,
  List<TextSelectionPoint> selectionEndpoints,
)
```

Returns the [Rect] covering the given selection in the given [RenderBox] in global coordinates.

## 实例属性

### primaryAnchor
The location that the toolbar should attempt to position itself at.

If the toolbar doesn't fit at this location, use [secondaryAnchor] if it exists.

### secondaryAnchor
The fallback position that should be used if [primaryAnchor] doesn't work.

