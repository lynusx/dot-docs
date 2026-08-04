---
title: Decoration
slug: Decoration-class
---

A description of a box decoration (a decoration applied to a [Rect]).

This class presents the abstract interface for all decorations. See [BoxDecoration] for a concrete example.

To actually paint a [Decoration], use the [createBoxPainter] method to obtain a [BoxPainter]. [Decoration] objects can be shared between boxes; [BoxPainter] objects can cache resources to make painting on a particular surface faster.

## 构造函数

### new

```dart
const Decoration()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 静态方法

### lerp

```dart
Decoration? lerp(Decoration? a, Decoration? b, double t)
```

Linearly interpolates between two [Decoration]s.

This attempts to use [lerpFrom] and [lerpTo] on `b` and `a` respectively to find a solution. If the two values can't directly be interpolated, then the interpolation is done via null (at `t == 0.5`).

{@macro dart.ui.shadow.lerp}

## 实例属性

### isComplex
no setter
Whether this decoration is complex enough to benefit from caching its painting.

### padding
no setter
Returns the insets to apply when using this decoration on a box that has contents, so that the contents do not overlap the edges of the decoration. For example, if the decoration draws a frame around its edge, the padding would return the distance by which to inset the children so as to not overlap the frame.

This only works for decorations that have absolute sizes. If the padding needed would change based on the size at which the decoration is drawn, then this will return incorrect padding values.

For example, when a [BoxDecoration] has [BoxShape.circle], the padding does not take into account that the circle is drawn in the center of the box regardless of the ratio of the box; it does not provide the extra padding that is implied by changing the ratio.

The value returned by this getter must be resolved (using [EdgeInsetsGeometry.resolve] to obtain an absolute [EdgeInsets]. (For example, [BorderDirectional] will return an [EdgeInsetsDirectional] for its [padding].)

## 实例方法

### createBoxPainter

```dart
BoxPainter createBoxPainter([VoidCallback onChanged])
```

Returns a [BoxPainter] that will paint this decoration.

The `onChanged` argument configures [BoxPainter.onChanged]. It can be omitted if there is no chance that the painter will change (for example, if it is a [BoxDecoration] with definitely no [DecorationImage]).

### debugAssertIsValid

```dart
bool debugAssertIsValid()
```

In debug mode, throws an exception if the object is not in a valid configuration. Otherwise, returns true.

This is intended to be used as follows:
```dart
assert(myDecoration.debugAssertIsValid());
```

### getClipPath

```dart
Path getClipPath(Rect rect, TextDirection textDirection)
```

Returns a closed [Path] that describes the outer edge of this decoration.

The default implementation throws. Subclasses must override this implementation to describe the clip path that should be applied to the decoration when it is used in a [Container] with an explicit [Clip] behavior.

See also:

- [Container.clipBehavior], which, if set, uses this method to determine the clip path to use.

### hitTest

```dart
bool hitTest(
  Size size,
  Offset position, {
  TextDirection? textDirection,
})
```

Tests whether the given point, on a rectangle of a given size, would be considered to hit the decoration or not. For example, if the decoration only draws a circle, this function might return true if the point was inside the circle and false otherwise.

The decoration may be sensitive to the [TextDirection]. The `textDirection` argument should therefore be provided. If it is known that the decoration is not affected by the text direction, then the argument may be omitted or set to null.

When a [Decoration] is painted in a [Container] or [DecoratedBox] (which is what [Container] uses), the `textDirection` parameter will be populated based on the ambient [Directionality] (by way of the [RenderDecoratedBox] renderer).

### lerpFrom

```dart
Decoration? lerpFrom(Decoration? a, double t)
```

Linearly interpolates from another [Decoration] (which may be of a different class) to `this`.

When implementing this method in subclasses, return null if this class cannot interpolate from `a`. In that case, [lerp] will try `a`'s [lerpTo] method instead. Classes should implement both [lerpFrom] and [lerpTo].

Supporting interpolating from null is recommended as the [Decoration.lerp] method uses this as a fallback when two classes can't interpolate between each other.

The `t` argument represents position on the timeline, with 0.0 meaning that the interpolation has not started, returning `a` (or something equivalent to `a`), 1.0 meaning that the interpolation has finished, returning `this` (or something equivalent to `this`), and values in between meaning that the interpolation is at the relevant point on the timeline between `a` and `this`. The interpolation can be extrapolated beyond 0.0 and 1.0, so negative values and values greater than 1.0 are valid (and can easily be generated by curves such as [Curves.elasticInOut]).

Values for `t` are usually obtained from an [Animation<double>], such as an [AnimationController].

Instead of calling this directly, use [Decoration.lerp].

### lerpTo

```dart
Decoration? lerpTo(Decoration? b, double t)
```

Linearly interpolates from `this` to another [Decoration] (which may be of a different class).

This is called if `b`'s [lerpFrom] did not know how to handle this class.

When implementing this method in subclasses, return null if this class cannot interpolate from `b`. In that case, [lerp] will apply a default behavior instead. Classes should implement both [lerpFrom] and [lerpTo].

Supporting interpolating to null is recommended as the [Decoration.lerp] method uses this as a fallback when two classes can't interpolate between each other.

The `t` argument represents position on the timeline, with 0.0 meaning that the interpolation has not started, returning `this` (or something equivalent to `this`), 1.0 meaning that the interpolation has finished, returning `b` (or something equivalent to `b`), and values in between meaning that the interpolation is at the relevant point on the timeline between `this` and `b`. The interpolation can be extrapolated beyond 0.0 and 1.0, so negative values and values greater than 1.0 are valid (and can easily be generated by curves such as [Curves.elasticInOut]).

Values for `t` are usually obtained from an [Animation<double>], such as an [AnimationController].

Instead of calling this directly, use [Decoration.lerp].

