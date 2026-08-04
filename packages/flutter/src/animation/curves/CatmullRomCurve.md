---
title: CatmullRomCurve
slug: CatmullRomCurve-class
---

An animation easing curve that passes smoothly through the given control points using a centripetal Catmull-Rom spline.

When this curve is evaluated with [transform], the values will interpolate smoothly from one control point to the next, passing through (0.0, 0.0), the given points, and then (1.0, 1.0).

{@macro flutter.animation.CatmullRomSpline}

This class uses a centripetal Catmull-Rom curve (a [CatmullRomSpline]) as its internal representation. The term centripetal implies that it won't form loops or self-intersections within a single segment, and corresponds to a Catmull-Rom α (alpha) value of 0.5.

See also:

- [CatmullRomSpline], the 2D spline that this curve uses to generate its values.
- A Wikipedia article on [centripetal Catmull-Rom splines](https://en.wikipedia.org/wiki/Centripetal_Catmull%E2%80%93Rom_spline).
- [CatmullRomCurve.new] for a description of the constraints put on the input control points.
- This [paper on using Catmull-Rom splines](http://faculty.cs.tamu.edu/schaefer/research/cr_cad.pdf).

## 构造函数

### new

```dart
CatmullRomCurve(List<Offset> controlPoints, {double tension = 0.0})
```

Constructs a centripetal [CatmullRomCurve].

It takes a list of two or more points that describe the points that the curve must pass through. See [controlPoints] for a description of the restrictions placed on control points. In addition to the given [controlPoints], the curve will begin with an implicit control point at (0.0, 0.0) and end with an implicit control point at (1.0, 1.0), so that the curve begins and ends at those points.

The optional [tension] argument controls how tightly the curve approaches the given `controlPoints`. It must be in the range 0.0 to 1.0, inclusive. It defaults to 0.0, which provides the smoothest curve. A value of 1.0 is equivalent to a linear interpolation between points.

The internal curve data structures are lazily computed the first time [transform] is called. If you would rather pre-compute the curve, use [CatmullRomCurve.precompute] instead.

See also:

- This [paper on using Catmull-Rom splines](http://faculty.cs.tamu.edu/schaefer/research/cr_cad.pdf).

### precompute

```dart
CatmullRomCurve.precompute(
  List<Offset> controlPoints, {
  double tension = 0.0,
})
```

Constructs a centripetal [CatmullRomCurve].

Same as [CatmullRomCurve.new], but it precomputes the internal curve data structures for a more predictable computation load.

## 静态方法

### validateControlPoints

```dart
bool validateControlPoints(
  List<Offset>? controlPoints, {
  double tension = 0.0,
  List<String>? reasons,
})
```

Validates that a given set of control points for a [CatmullRomCurve] is well-formed and will not produce a spline that self-intersects.

This method is also used in debug mode to validate a curve to make sure that it won't violate the contract for the [CatmullRomCurve.new] constructor.

If in debug mode, and `reasons` is non-null, this function will fill in `reasons` with descriptions of the problems encountered. The `reasons` argument is ignored in release mode.

In release mode, this function can be used to decide if a proposed modification to the curve will result in a valid curve.

## 实例属性

### controlPoints
The control points used to create this curve.

The `dx` value of each [Offset] in [controlPoints] represents the animation value at which the curve should pass through the `dy` value of the same control point.

The [controlPoints] list must meet the following criteria:

- The list must contain at least two points.
- The X value of each point must be greater than 0.0 and less then 1.0.
- The X values of each point must be greater than the previous point's X value (i.e. monotonically increasing). The Y values are not constrained.
- The resulting spline must be single-valued in X. That is, for each X value, there must be exactly one Y value. This means that the control points must not generated a spline that loops or overlaps itself.

The static function [validateControlPoints] can be used to check that these conditions are met, and will return true if they are. In debug mode, it will also optionally return a list of reasons in text form. In debug mode, the constructor will assert that these conditions are met and print the reasons if the assert fires.

When the curve is evaluated with [transform], the values will interpolate smoothly from one control point to the next, passing through (0.0, 0.0), the given control points, and (1.0, 1.0).

### tension
The "tension" of the curve.

The [tension] attribute controls how tightly the curve approaches the given [controlPoints]. It must be in the range 0.0 to 1.0, inclusive. It is optional, and defaults to 0.0, which provides the smoothest curve. A value of 1.0 is equivalent to a linear interpolation between control points.

