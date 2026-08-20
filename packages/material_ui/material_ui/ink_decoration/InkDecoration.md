---
title: InkDecoration
slug: InkDecoration-class
---

A decoration on a part of a [Material].

This object is rarely created directly. Instead of creating an ink decoration directly, consider using an [Ink] widget, which uses this class in combination with [Padding] and [ConstrainedBox] to draw a decoration on a [Material].

See also:

- [Ink], the corresponding widget.
- [InkResponse], which uses gestures to trigger ink highlights and ink splashes in the parent [Material].
- [InkWell], which is a rectangular [InkResponse] (the most common type of ink response).
- [Material], which is the widget on which the ink is painted.

## 构造函数

### new

```dart
InkDecoration({
  required Decoration? decoration,
  bool isVisible = true,
  required ImageConfiguration _configuration,
  required MaterialInkController controller,
  required RenderBox referenceBox,
  VoidCallback? onRemoved,
})
```

Draws a decoration on a [Material].

## 实例属性

### configuration

no setter
The configuration to pass to the [BoxPainter] obtained from the [decoration], when painting.

The [ImageConfiguration.size] field is ignored (and replaced by the size of the [referenceBox], at paint time).

### decoration

no setter
What to paint on the [Material].

The decoration is painted at the position and size of the [referenceBox], on the [Material] that owns the [controller].

### isVisible

no setter
Whether the decoration should be painted.

Defaults to true.
