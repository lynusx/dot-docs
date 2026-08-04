---
title: ThreePointCubic
slug: ThreePointCubic-class
---

A cubic polynomial composed of two curves that share a common center point.

The curve runs through three points: (0,0), the [midpoint], and (1,1).

The [Curves] class contains a curve defined with this class: [Curves.easeInOutCubicEmphasized].

The [ThreePointCubic] class implements third-order Bézier curves, where two curves share an interior [midpoint] that the curve passes through. If the control points surrounding the middle point ([b1], and [a2]) are not collinear with the middle point, then the curve's derivative will have a discontinuity (a cusp) at the shared middle point.

See also:

- [Curves], where many more predefined curves are available.
- [Cubic], which defines a single cubic polynomial.
- [CatmullRomCurve], a curve which passes through specific values.

## 构造函数

### new

```dart
const ThreePointCubic(
  Offset a1,
  Offset b1,
  Offset midpoint,
  Offset a2,
  Offset b2,
)
```

Creates two cubic curves that share a common control point.

Rather than creating a new instance, consider using one of the common three-point cubic curves in [Curves].

The arguments correspond to the control points for the two curves, including the [midpoint], but do not include the two implied end points at (0,0) and (1,1), which are fixed.

## 实例属性

### a1
The coordinates of the first control point of the first curve.

The line through the point (0, 0) and this control point is tangent to the curve at the point (0, 0).

### a2
The coordinates of the first control point of the second curve.

The line through the [midpoint] and this control point is tangent to the curve approaching the [midpoint].

### b1
The coordinates of the second control point of the first curve.

The line through the [midpoint] and this control point is tangent to the curve approaching the [midpoint].

### b2
The coordinates of the second control point of the second curve.

The line through the point (1, 1) and this control point is tangent to the curve at (1, 1).

### midpoint
The coordinates of the middle shared point.

The curve will go through this point. If the control points surrounding this middle point ([b1], and [a2]) are not colinear with this point, then the curve's derivative will have a discontinuity (a cusp) at this point.

