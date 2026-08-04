---
title: paintBorder
slug: paintBorder-function
---

```dart
void paintBorder(
  Canvas canvas,
  Rect rect, {
  BorderSide top = BorderSide.none,
  BorderSide right = BorderSide.none,
  BorderSide bottom = BorderSide.none,
  BorderSide left = BorderSide.none,
})
```

Paints a border around the given rectangle on the canvas.

The four sides can be independently specified. They are painted in the order top, right, bottom, left. This is only notable if the widths of the borders and the size of the given rectangle are such that the border sides will overlap each other. No effort is made to optimize the rendering of uniform borders (where all the borders have the same configuration); to render a uniform border, consider using [Canvas.drawRect] directly.

See also:

- [paintImage], which paints an image in a rectangle on a canvas.
- [Border], which uses this function to paint its border when the border is not uniform.
- [BoxDecoration], which describes its border using the [Border] class.

