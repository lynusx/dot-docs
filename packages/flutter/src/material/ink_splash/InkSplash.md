---
title: InkSplash
slug: InkSplash-class
---

A visual reaction on a piece of [Material] to user input.

A circular ink feature whose origin starts at the input touch point and whose radius expands from zero.

This object is rarely created directly. Instead of creating an ink splash directly, consider using an [InkResponse] or [InkWell] widget, which uses gestures (such as tap and long-press) to trigger ink splashes.

See also:

- [InkRipple], which is an ink splash feature that expands more aggressively than this class does.
- [InkResponse], which uses gestures to trigger ink highlights and ink splashes in the parent [Material].
- [InkWell], which is a rectangular [InkResponse] (the most common type of ink response).
- [Material], which is the widget on which the ink splash is painted.
- [InkHighlight], which is an ink feature that emphasizes a part of a [Material].
- [Ink], a convenience widget for drawing images and other decorations on Material widgets.

## 构造函数

### new

```dart
InkSplash({
  required MaterialInkController controller,
  required RenderBox referenceBox,
  required TextDirection textDirection,
  Offset? position,
  required Color color,
  bool containedInkWell = false,
  RectCallback? rectCallback,
  BorderRadius? borderRadius,
  ShapeBorder? customBorder,
  double? radius,
  VoidCallback? onRemoved,
})
```

Begin a splash, centered at position relative to [referenceBox].

The [controller] argument is typically obtained via `Material.of(context)`.

If `containedInkWell` is true, then the splash will be sized to fit the well rectangle, then clipped to it when drawn. The well rectangle is the box returned by `rectCallback`, if provided, or otherwise is the bounds of the [referenceBox].

If `containedInkWell` is false, then `rectCallback` should be null. The ink splash is clipped only to the edges of the [Material]. This is the default.

When the splash is removed, `onRemoved` will be called.

## 静态属性

### splashFactory
Used to specify this type of ink splash for an [InkWell], [InkResponse], material [Theme], or [ButtonStyle].

