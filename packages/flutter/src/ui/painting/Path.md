---
title: Path
slug: Path-class
---

A complex, one-dimensional subset of a plane.

A path consists of a number of sub-paths, and a _current point_.

Sub-paths consist of segments of various types, such as lines, arcs, or beziers. Sub-paths can be open or closed, and can self-intersect.

Closed sub-paths enclose a (possibly discontiguous) region of the plane based on the current [fillType].

The _current point_ is initially at the origin. After each operation adding a segment to a sub-path, the current point is updated to the end of that segment.

Paths can be drawn on canvases using [Canvas.drawPath], and can used to create clip regions using [Canvas.clipPath].

## 构造函数

### from

```dart
Path.from(Path source)
```

Creates a copy of another [Path].

This copy is fast and does not require additional memory unless either the `source` path or the path returned by this constructor are modified.

## 静态方法

### combine

```dart
Path combine(PathOperation operation, Path path1, Path path2)
```

Combines the two paths according to the manner specified by the given `operation`.

The resulting path will be constructed from non-overlapping contours. The curve order is reduced where possible so that cubics may be turned into quadratics, and quadratics maybe turned into lines.

## 实例属性

### fillType
no setter
Determines how the interior of this path is calculated.

Defaults to the non-zero winding rule, [PathFillType.nonZero].

## 实例方法

### addArc

```dart
void addArc(Rect oval, double startAngle, double sweepAngle)
```

Adds a new sub-path with one arc segment that consists of the arc that follows the edge of the oval bounded by the given rectangle, from startAngle radians around the oval up to startAngle + sweepAngle radians around the oval, with zero radians being the point on the right hand side of the oval that crosses the horizontal line that intersects the center of the rectangle and with positive angles going clockwise around the oval.

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_add_arc.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_add_arc_dark.png#gh-dark-mode-only)

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_add_arc_ccw.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_add_arc_ccw_dark.png#gh-dark-mode-only)

### addOval

```dart
void addOval(Rect oval)
```

Adds a new sub-path that consists of a curve that forms the ellipse that fills the given rectangle.

To add a circle, pass an appropriate rectangle as `oval`. [Rect.fromCircle] can be used to easily describe the circle's center [Offset] and radius.

### addPath

```dart
void addPath(Path path, Offset offset, {Float64List? matrix4})
```

Adds the sub-paths of `path`, offset by `offset`, to this path.

If `matrix4` is specified, the path will be transformed by this matrix after the matrix is translated by the given offset. The matrix is a 4x4 matrix stored in column major order.

### addPolygon

```dart
void addPolygon(List<Offset> points, bool close)
```

Adds a new sub-path with a sequence of line segments that connect the given points.

If `close` is true, a final line segment will be added that connects the last point to the first point.

The `points` argument is interpreted as offsets from the origin.

### addRRect

```dart
void addRRect(RRect rrect)
```

Adds a new sub-path that consists of the straight lines and curves needed to form the rounded rectangle described by the argument.

### addRSuperellipse

```dart
void addRSuperellipse(RSuperellipse rsuperellipse)
```

Adds a new sub-path that consists of curves needed to form the rounded superellipse described by the argument.

### addRect

```dart
void addRect(Rect rect)
```

Adds a new sub-path that consists of four lines that outline the given rectangle.

### arcTo

```dart
void arcTo(
  Rect rect,
  double startAngle,
  double sweepAngle,
  bool forceMoveTo,
)
```

If the `forceMoveTo` argument is false, adds a straight line segment and an arc segment.

If the `forceMoveTo` argument is true, starts a new sub-path consisting of an arc segment.

In either case, the arc segment consists of the arc that follows the edge of the oval bounded by the given rectangle, from startAngle radians around the oval up to startAngle + sweepAngle radians around the oval, with zero radians being the point on the right hand side of the oval that crosses the horizontal line that intersects the center of the rectangle and with positive angles going clockwise around the oval.

The line segment added if `forceMoveTo` is false starts at the current point and ends at the start of the arc. Note that this method does not draw anything if the [sweepAngle] is a multiple of $2\pi$ (e.g., $2\pi$, $4\pi$). If you need to draw a full circle or an overlapping arc, use [addArc] as a workaround.

### arcToPoint

```dart
void arcToPoint(
  Offset arcEnd, {
  Radius radius = Radius.zero,
  double rotation = 0.0,
  bool largeArc = false,
  bool clockwise = true,
})
```

Appends up to four conic curves weighted to describe an oval of `radius` and rotated by `rotation` (measured in degrees and clockwise).

The first curve begins from the last point in the path and the last ends at `arcEnd`. The curves follow a path in a direction determined by `clockwise` and `largeArc` in such a way that the sweep angle is always less than 360 degrees.

A simple line is appended if either radii are zero or the last point in the path is `arcEnd`. The radii are scaled to fit the last path point if both are greater than zero but too small to describe an arc.

### close

```dart
void close()
```

Closes the last sub-path, as if a straight line had been drawn from the current point to the first point of the sub-path.

### computeMetrics

```dart
PathMetrics computeMetrics({bool forceClosed = false})
```

Creates a [PathMetrics] object for this path, which can describe various properties about the contours of the path.

A [Path] is made up of zero or more contours. A contour is made up of connected curves and segments, created via methods like [lineTo], [cubicTo], [arcTo], [quadraticBezierTo], their relative counterparts, as well as the add* methods such as [addRect]. Creating a new [Path] starts a new contour once it has any drawing instructions, and another new contour is started for each [moveTo] instruction.

A [PathMetric] object describes properties of an individual contour, such as its length, whether it is closed, what the tangent vector of a particular offset along the path is. It also provides a method for creating sub-paths: [PathMetric.extractPath].

Calculating [PathMetric] objects is not trivial. The [PathMetrics] object returned by this method is a lazy [Iterable], meaning it only performs calculations when the iterator is moved to the next [PathMetric]. Callers that wish to memoize this iterable can easily do so by using [Iterable.toList] on the result of this method. In particular, callers looking for information about how many contours are in the path should either store the result of `path.computeMetrics().length`, or should use `path.computeMetrics().toList()` so they can repeatedly check the length, since calling `Iterable.length` causes traversal of the entire iterable.

In particular, callers should be aware that [PathMetrics.length] is the number of contours, **not the length of the path**. To get the length of a contour in a path, use [PathMetric.length].

Zero-length contours (where the start and end points are the same, such as `Path()..lineTo(0, 0)`) are not included in the returned [PathMetrics]. Only contours with a positive length will have a corresponding [PathMetric].

If `forceClosed` is set to true, the contours of the path will be measured as if they had been closed, even if they were not explicitly closed.

### conicTo

```dart
void conicTo(double x1, double y1, double x2, double y2, double w)
```

Adds a bezier segment that curves from the current point to the given point (x2,y2), using the control points (x1,y1) and the weight w. If the weight is greater than 1, then the curve is a hyperbola; if the weight equals 1, it's a parabola; and if it is less than 1, it is an ellipse.

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_conic_to.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_conic_to_dark.png#gh-dark-mode-only)

### contains

```dart
bool contains(Offset point)
```

Tests to see if the given point is within the path. (That is, whether the point would be in the visible portion of the path if the path was used with [Canvas.clipPath].)

The `point` argument is interpreted as an offset from the origin.

Returns true if the point is in the path, and false otherwise.

### cubicTo

```dart
void cubicTo(
  double x1,
  double y1,
  double x2,
  double y2,
  double x3,
  double y3,
)
```

Adds a cubic bezier segment that curves from the current point to the given point (x3,y3), using the control points (x1,y1) and (x2,y2).

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_cubic_to.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_cubic_to_dark.png#gh-dark-mode-only)

### extendWithPath

```dart
void extendWithPath(
  Path path,
  Offset offset, {
  Float64List? matrix4,
})
```

Adds the sub-paths of `path`, offset by `offset`, to this path. The current sub-path is extended with the first sub-path of `path`, connecting them with a lineTo if necessary.

If `matrix4` is specified, the path will be transformed by this matrix after the matrix is translated by the given `offset`.  The matrix is a 4x4 matrix stored in column major order.

### getBounds

```dart
Rect getBounds()
```

Computes the bounding rectangle for this path.

A path containing only axis-aligned points on the same straight line will have no area, and therefore `Rect.isEmpty` will return true for such a path. Consider checking `rect.width + rect.height > 0.0` instead, or using the [computeMetrics] API to check the path length.

For many more elaborate paths, the bounds may be inaccurate.  For example, when a path contains a circle, the points used to compute the bounds are the circle's implied control points, which form a square around the circle; if the circle has a transformation applied using [transform] then that square is rotated, and the (axis-aligned, non-rotated) bounding box therefore ends up grossly overestimating the actual area covered by the circle.

### lineTo

```dart
void lineTo(double x, double y)
```

Adds a straight line segment from the current point to the given point.

### moveTo

```dart
void moveTo(double x, double y)
```

Starts a new sub-path at the given coordinate.

### quadraticBezierTo

```dart
void quadraticBezierTo(double x1, double y1, double x2, double y2)
```

Adds a quadratic bezier segment that curves from the current point to the given point (x2,y2), using the control point (x1,y1).

![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_quadratic_to.png#gh-light-mode-only) ![](https://flutter.github.io/assets-for-api-docs/assets/dart-ui/path_quadratic_to_dark.png#gh-dark-mode-only)

### relativeArcToPoint

```dart
void relativeArcToPoint(
  Offset arcEndDelta, {
  Radius radius = Radius.zero,
  double rotation = 0.0,
  bool largeArc = false,
  bool clockwise = true,
})
```

Appends up to four conic curves weighted to describe an oval of `radius` and rotated by `rotation` (measured in degrees and clockwise).

The last path point is described by (px, py).

The first curve begins from the last point in the path and the last ends at `arcEndDelta.dx + px` and `arcEndDelta.dy + py`. The curves follow a path in a direction determined by `clockwise` and `largeArc` in such a way that the sweep angle is always less than 360 degrees.

A simple line is appended if either radii are zero, or, both `arcEndDelta.dx` and `arcEndDelta.dy` are zero. The radii are scaled to fit the last path point if both are greater than zero but too small to describe an arc.

### relativeConicTo

```dart
void relativeConicTo(
  double x1,
  double y1,
  double x2,
  double y2,
  double w,
)
```

Adds a bezier segment that curves from the current point to the point at the offset (x2,y2) from the current point, using the control point at the offset (x1,y1) from the current point and the weight w. If the weight is greater than 1, then the curve is a hyperbola; if the weight equals 1, it's a parabola; and if it is less than 1, it is an ellipse.

### relativeCubicTo

```dart
void relativeCubicTo(
  double x1,
  double y1,
  double x2,
  double y2,
  double x3,
  double y3,
)
```

Adds a cubic bezier segment that curves from the current point to the point at the offset (x3,y3) from the current point, using the control points at the offsets (x1,y1) and (x2,y2) from the current point.

### relativeLineTo

```dart
void relativeLineTo(double dx, double dy)
```

Adds a straight line segment from the current point to the point at the given offset from the current point.

### relativeMoveTo

```dart
void relativeMoveTo(double dx, double dy)
```

Starts a new sub-path at the given offset from the current point.

### relativeQuadraticBezierTo

```dart
void relativeQuadraticBezierTo(
  double x1,
  double y1,
  double x2,
  double y2,
)
```

Adds a quadratic bezier segment that curves from the current point to the point at the offset (x2,y2) from the current point, using the control point at the offset (x1,y1) from the current point.

### reset

```dart
void reset()
```

Clears the [Path] object of all sub-paths, returning it to the same state it had when it was created. The _current point_ is reset to the origin.

### shift

```dart
Path shift(Offset offset)
```

Returns a copy of the path with all the segments of every sub-path translated by the given offset.

### transform

```dart
Path transform(Float64List matrix4)
```

Returns a copy of the path with all the segments of every sub-path transformed by the given matrix.

