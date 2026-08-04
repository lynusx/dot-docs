---
title: ShapeBorder
slug: ShapeBorder-class
---

Base class for shape outlines.

This class handles how to add multiple borders together. Subclasses define various shapes, like circles ([CircleBorder]), rounded rectangles ([RoundedRectangleBorder]), continuous rectangles ([ContinuousRectangleBorder]), or beveled rectangles ([BeveledRectangleBorder]).

See also:

- [ShapeDecoration], which can be used with [DecoratedBox] to show a shape.
- [Material] (and many other widgets in the Material library), which takes a [ShapeBorder] to define its shape.
- [NotchedShape], which describes a shape with a hole in it.

## 构造函数

### new

```dart
const ShapeBorder()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 静态方法

### lerp

```dart
ShapeBorder? lerp(ShapeBorder? a, ShapeBorder? b, double t)
```

Linearly interpolates between two [ShapeBorder]s.

This first tries the forward interpolation, by calling `b.lerpFrom(a, t)` and then `a.lerpTo(b, t)`. If both return null, this tries the same interpolation on the reversed timeline, by calling `b.lerpTo(a, 1.0 - t)` and then `a.lerpFrom(b, 1.0 - t)`. If all of these methods return null, this returns `a` before `t=0.5` and `b` after `t=0.5`.

{@macro dart.ui.shadow.lerp}

## 实例属性

### dimensions
no setter
The widths of the sides of this border represented as an [EdgeInsets].

Specifically, this is the amount by which a rectangle should be inset so as to avoid painting over any important part of the border. It is the amount by which additional borders will be inset before they are drawn.

This can be used, for example, with a [Padding] widget to inset a box by the size of these borders.

Shapes that have a fixed ratio regardless of the area on which they are painted, or that change their rendering based on the size they are given when painting (for instance [CircleBorder]), will not return valid [dimensions] information because they cannot know their eventual size when computing their [dimensions].

### preferPaintInterior
no setter
Reports whether [paintInterior] is implemented.

Classes such as [ShapeDecoration] prefer to use [paintInterior] if this getter returns true. This is intended to enable faster painting; instead of computing a shape using [getOuterPath] and then drawing it using [Canvas.drawPath], the path can be drawn directly to the [Canvas] using dedicated methods such as [Canvas.drawRect] or [Canvas.drawCircle].

By default, this getter returns false.

Subclasses that implement [paintInterior] should override this to return true. Subclasses should only override [paintInterior] if doing so enables faster rendering than is possible with [Canvas.drawPath] (so, in particular, subclasses should not call [Canvas.drawPath] in [paintInterior]).

See also:

- [paintInterior], whose API documentation has an example implementation.

## 实例方法

### add

```dart
ShapeBorder? add(ShapeBorder other, {bool reversed = false})
```

Attempts to create a new object that represents the amalgamation of `this` border and the `other` border.

If the type of the other border isn't known, or the given instance cannot be reasonably added to this instance, then this should return null.

This method is used by the [operator +] implementation.

The `reversed` argument is true if this object was the right operand of the `+` operator, and false if it was the left operand.

### getInnerPath

```dart
Path getInnerPath(Rect rect, {TextDirection? textDirection})
```

Create a [Path] that describes the inner edge of the border.

This path must not cross the path given by [getOuterPath] for the same [Rect].

To obtain a [Path] that describes the area of the border itself, set the [Path.fillType] of the returned object to [PathFillType.evenOdd], and add to this object the path returned from [getOuterPath] (using [Path.addPath]).

The `textDirection` argument must be provided and non-null if the border has a text direction dependency (for example if it is expressed in terms of "start" and "end" instead of "left" and "right"). It may be null if the border will not need the text direction to paint itself.

See also:

- [getOuterPath], which creates the path for the outer edge.
- [Path.contains], which can tell if an [Offset] is within a [Path].

### getOuterPath

```dart
Path getOuterPath(Rect rect, {TextDirection? textDirection})
```

Create a [Path] that describes the outer edge of the border.

This path must not cross the path given by [getInnerPath] for the same [Rect].

To obtain a [Path] that describes the area of the border itself, set the [Path.fillType] of the returned object to [PathFillType.evenOdd], and add to this object the path returned from [getInnerPath] (using [Path.addPath]).

The `textDirection` argument must be provided non-null if the border has a text direction dependency (for example if it is expressed in terms of "start" and "end" instead of "left" and "right"). It may be null if the border will not need the text direction to paint itself.

See also:

- [getInnerPath], which creates the path for the inner edge.
- [Path.contains], which can tell if an [Offset] is within a [Path].

### lerpFrom

```dart
ShapeBorder? lerpFrom(ShapeBorder? a, double t)
```

Linearly interpolates from another [ShapeBorder] (possibly of another class) to `this`.

When implementing this method in subclasses, return null if this class cannot interpolate from `a`. In that case, [lerp] will try other ways to interpolate between the two borders before applying a default behavior. If `a` is null, this must not return null.

The base class implementation handles the case of `a` being null by deferring to [scale].

The `t` argument represents position on the timeline, with 0.0 meaning that the interpolation has not started, returning `a` (or something equivalent to `a`), 1.0 meaning that the interpolation has finished, returning `this` (or something equivalent to `this`), and values in between meaning that the interpolation is at the relevant point on the timeline between `a` and `this`. The interpolation can be extrapolated beyond 0.0 and 1.0, so negative values and values greater than 1.0 are valid (and can easily be generated by curves such as [Curves.elasticInOut]).

Values for `t` are usually obtained from an [Animation<double>], such as an [AnimationController].

Instead of calling this directly, use [ShapeBorder.lerp].

### lerpTo

```dart
ShapeBorder? lerpTo(ShapeBorder? b, double t)
```

Linearly interpolates from `this` to another [ShapeBorder] (possibly of another class).

When implementing this method in subclasses, return null if this class cannot interpolate to `b`. In that case, [lerp] will try other ways to interpolate between the two borders before applying a default behavior. If `b` is null, this must not return null.

The base class implementation handles the case of `b` being null by deferring to [scale].

The `t` argument represents position on the timeline, with 0.0 meaning that the interpolation has not started, returning `this` (or something equivalent to `this`), 1.0 meaning that the interpolation has finished, returning `b` (or something equivalent to `b`), and values in between meaning that the interpolation is at the relevant point on the timeline between `this` and `b`. The interpolation can be extrapolated beyond 0.0 and 1.0, so negative values and values greater than 1.0 are valid (and can easily be generated by curves such as [Curves.elasticInOut]).

Values for `t` are usually obtained from an [Animation<double>], such as an [AnimationController].

Instead of calling this directly, use [ShapeBorder.lerp].

### paint

```dart
void paint(Canvas canvas, Rect rect, {TextDirection? textDirection})
```

Paints the border within the given [Rect] on the given [Canvas].

The `textDirection` argument must be provided and non-null if the border has a text direction dependency (for example if it is expressed in terms of "start" and "end" instead of "left" and "right"). It may be null if the border will not need the text direction to paint itself.

### paintInterior

```dart
void paintInterior(
  Canvas canvas,
  Rect rect,
  Paint paint, {
  TextDirection? textDirection,
})
```

Paint a canvas with the appropriate shape.

On [ShapeBorder] subclasses whose [preferPaintInterior] method returns true, this should be faster than using [Canvas.drawPath] with the path provided by [getOuterPath]. (If [preferPaintInterior] returns false, then this method asserts in debug mode and does nothing in release mode.)

Subclasses are expected to implement this method when the [Canvas] API has a dedicated method to draw the relevant shape. For example, [CircleBorder] uses this to call [Canvas.drawCircle], and [RoundedRectangleBorder] uses this to call [Canvas.drawRRect].

Subclasses that implement this must ensure that calling [paintInterior] is semantically equivalent to (i.e. renders the same pixels as) calling [Canvas.drawPath] with the same [Paint] and the [Path] returned from [getOuterPath], and must also override [preferPaintInterior] to return true.

For example, a shape that draws a rectangle might implement [getOuterPath], [paintInterior], and [preferPaintInterior] as follows:

```dart
class RectangleBorder extends OutlinedBorder {
  // ...

  @override
  Path getOuterPath(Rect rect, { TextDirection? textDirection }) {
   return Path()
     ..addRect(rect);
  }

  @override
  void paintInterior(Canvas canvas, Rect rect, Paint paint, {TextDirection? textDirection}) {
   canvas.drawRect(rect, paint);
  }

  @override
  bool get preferPaintInterior => true;

  // ...
}
```

When a shape can only be drawn using path, [preferPaintInterior] must return false. In that case, classes such as [ShapeDecoration] will cache the path from [getOuterPath] and call [Canvas.drawPath] directly.

### scale

```dart
ShapeBorder scale(double t)
```

Creates a copy of this border, scaled by the factor `t`.

Typically this means scaling the width of the border's side, but it can also include scaling other artifacts of the border, e.g. the border radius of a [RoundedRectangleBorder].

The `t` argument represents the multiplicand, or the position on the timeline for an interpolation from nothing to `this`, with 0.0 meaning that the object returned should be the nil variant of this object, 1.0 meaning that no change should be applied, returning `this` (or something equivalent to `this`), and other values meaning that the object should be multiplied by `t`. Negative values are allowed but may be meaningless (they correspond to extrapolating the interpolation from this object to nothing, and going beyond nothing)

Values for `t` are usually obtained from an [Animation<double>], such as an [AnimationController].

See also:

- [BorderSide.scale], which most [ShapeBorder] subclasses defer to for the actual computation.

## 操作符

### +

```dart
ShapeBorder operator +(ShapeBorder other)
```

Creates a new border consisting of the two borders on either side of the operator.

If the borders belong to classes that know how to add themselves, then this results in a new border that represents the intelligent addition of those two borders (see [add]). Otherwise, an object is returned that merely paints the two borders sequentially, with the left hand operand on the inside and the right hand operand on the outside.

