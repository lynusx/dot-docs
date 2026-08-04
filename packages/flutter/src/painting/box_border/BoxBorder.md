---
title: BoxBorder
slug: BoxBorder-class
---

Base class for box borders that can paint as rectangles, circles, or rounded rectangles.

This class is extended by [Border] and [BorderDirectional] to provide concrete versions of four-sided borders using different conventions for specifying the sides.

The only API difference that this class introduces over [ShapeBorder] is that its [paint] method takes additional arguments.

See also:

- [BorderSide], which is used to describe each side of the box.
- [RoundedRectangleBorder], another way of describing a box's border.
- [CircleBorder], another way of describing a circle border.
- [BoxDecoration], which uses a [BoxBorder] to describe its borders.

## 构造函数

### new

```dart
const BoxBorder()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

### all

```dart
BoxBorder.all({
  Color color,
  double width,
  BorderStyle style,
  double strokeAlign,
})
```

A uniform [Border] with all sides the same color and width.

The sides default to black solid borders, one logical pixel wide.

### fromBorderSide

```dart
const BoxBorder.fromBorderSide(BorderSide side)
```

Creates a [Border] whose sides are all the same.

### fromLTRB

```dart
BoxBorder.fromLTRB({
  BorderSide top = BorderSide.none,
  BorderSide right = BorderSide.none,
  BorderSide bottom = BorderSide.none,
  BorderSide left = BorderSide.none,
})
```

Creates a [Border].

All the sides of the border default to [BorderSide.none].

### fromSTEB

```dart
BoxBorder.fromSTEB({
  BorderSide top = BorderSide.none,
  BorderSide start = BorderSide.none,
  BorderSide end = BorderSide.none,
  BorderSide bottom = BorderSide.none,
})
```

Creates a [BorderDirectional].

The [start] and [end] sides represent the horizontal sides; the start side is on the leading edge given the reading direction, and the end side is on the trailing edge. They are resolved during [paint].

All the sides of the border default to [BorderSide.none].

### symmetric

```dart
const BoxBorder.symmetric({BorderSide vertical, BorderSide horizontal})
```

Creates a [Border] with symmetrical vertical and horizontal sides.

The `vertical` argument applies to the [left] and [right] sides, and the `horizontal` argument applies to the [top] and [bottom] sides.

All arguments default to [BorderSide.none].

## 静态方法

### lerp

```dart
BoxBorder? lerp(BoxBorder? a, BoxBorder? b, double t)
```

Linearly interpolate between two borders.

If a border is null, it is treated as having four [BorderSide.none] borders.

This supports interpolating between [Border] and [BorderDirectional] objects. If both objects are different types but both have sides on one or both of their lateral edges (the two sides that aren't the top and bottom) other than [BorderSide.none], then the sides are interpolated by reducing `a`'s lateral edges to [BorderSide.none] over the first half of the animation, and then bringing `b`'s lateral edges _from_ [BorderSide.none] over the second half of the animation.

Other [BoxBorder] subclasses can support this method by overriding [lerpFrom] or [lerpTo] to return a [BoxBorder]. If neither border can interpolate the other, this returns `a` before `t=0.5` and `b` after `t=0.5`.

{@macro dart.ui.shadow.lerp}

### paintNonUniformBorder

```dart
void paintNonUniformBorder(
  Canvas canvas,
  Rect rect, {
  required BorderRadius? borderRadius,
  required TextDirection? textDirection,
  BoxShape shape = BoxShape.rectangle,
  BorderSide top = BorderSide.none,
  BorderSide right = BorderSide.none,
  BorderSide bottom = BorderSide.none,
  BorderSide left = BorderSide.none,
  required Color color,
})
```

Paints a Border with different widths, styles and strokeAligns, on any borderRadius while using a single color.

See also:

- [paintBorder], which supports multiple colors but not borderRadius.
- [paint], which calls this method.

## 实例属性

### bottom
no setter
The bottom side of this border.

### isUniform
no setter
Whether all four sides of the border are identical. Uniform borders are typically more efficient to paint.

A uniform border by definition has no text direction dependency and therefore could be expressed as a [Border], even if it is currently a [BorderDirectional]. A uniform border can also be expressed as a [RoundedRectangleBorder].

### top
no setter
The top side of this border.

This getter is available on both [Border] and [BorderDirectional]. If [isUniform] is true, then this is the same style as all the other sides.

## 实例方法

### paint

```dart
void paint(
  Canvas canvas,
  Rect rect, {
  TextDirection? textDirection,
  BoxShape shape = BoxShape.rectangle,
  BorderRadius? borderRadius,
})
```

override
Paints the border within the given [Rect] on the given [Canvas].

This is an extension of the [ShapeBorder.paint] method. It allows [BoxBorder] borders to be applied to different [BoxShape]s and with different [borderRadius] parameters, without changing the [BoxBorder] object itself.

The `shape` argument specifies the [BoxShape] to draw the border on.

If the `shape` is specifies a rectangular box shape ([BoxShape.rectangle]), then the `borderRadius` argument describes the corners of the rectangle.

The [getInnerPath] and [getOuterPath] methods do not know about the `shape` and `borderRadius` arguments.

See also:

- [paintBorder], which is used if the border has non-uniform colors or styles and no borderRadius.
- [Border.paint], similar to this method, includes additional comments and provides more details on each parameter than described here.

