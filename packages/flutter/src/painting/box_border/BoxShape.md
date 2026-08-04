---
title: BoxShape
slug: BoxShape-enum
---

The shape to use when rendering a [Border] or [BoxDecoration].

Consider using [ShapeBorder] subclasses directly (with [ShapeDecoration]), instead of using [BoxShape] and [Border], if the shapes will need to be interpolated or animated. The [Border] class cannot interpolate between different shapes.

## 枚举值

### rectangle
An axis-aligned rectangle, optionally with rounded corners.

The amount of corner rounding, if any, is determined by the border radius specified by classes such as [BoxDecoration] or [Border]. The rectangle's edges match those of the box in which it is painted.

See also:

- [RoundedRectangleBorder], the equivalent [ShapeBorder].

### circle
A circle centered in the middle of the box into which the [Border] or [BoxDecoration] is painted. The diameter of the circle is the shortest dimension of the box, either the width or the height, such that the circle touches the edges of the box.

See also:

- [CircleBorder], the equivalent [ShapeBorder].

