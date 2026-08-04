---
title: BorderSide
slug: BorderSide-class
---

A side of a border of a box.

A [Border] consists of four [BorderSide] objects: [Border.top], [Border.left], [Border.right], and [Border.bottom].

Setting [BorderSide.width] to 0.0 will result in hairline rendering; see [BorderSide.width] for a more involved explanation.

{@tool snippet}
This sample shows how [BorderSide] objects can be used in a [Container], via a [BoxDecoration] and a [Border], to decorate some [Text]. In this example, the text has a thick bar above it that is light blue, and a thick bar below it that is a darker shade of blue.

```dart
Container(
  padding: const EdgeInsets.all(8.0),
  decoration: BoxDecoration(
    border: Border(
      top: BorderSide(width: 16.0, color: Colors.lightBlue.shade50),
      bottom: BorderSide(width: 16.0, color: Colors.lightBlue.shade900),
    ),
  ),
  child: const Text('Flutter in the sky', textAlign: TextAlign.center),
)
```
{@end-tool}

See also:

- [Border], which uses [BorderSide] objects to represent its sides.
- [BoxDecoration], which optionally takes a [Border] object.
- [TableBorder], which is similar to [Border] but has two more sides ([TableBorder.horizontalInside] and [TableBorder.verticalInside]), both of which are also [BorderSide] objects.

## 构造函数

### new

```dart
const BorderSide({
  Color color = const Color(0xFF000000),
  double width = 1.0,
  BorderStyle style = BorderStyle.solid,
  double strokeAlign = strokeAlignInside,
})
```

Creates the side of a border.

By default, the border is 1.0 logical pixels wide and solid black.

## 静态属性

### none
A hairline black border that is not rendered.

### strokeAlignCenter
The border is drawn on the center of the border path, with half of the [BorderSide.width] on the inside, and the other half on the outside of the path.

This is a constant for use with [strokeAlign].

### strokeAlignInside
The border is drawn fully inside of the border path.

This is a constant for use with [strokeAlign].

This is the default value for [strokeAlign].

### strokeAlignOutside
The border is drawn on the outside of the border path.

This is a constant for use with [strokeAlign].

## 静态方法

### canMerge

```dart
bool canMerge(BorderSide a, BorderSide b)
```

Whether the two given [BorderSide]s can be merged using [BorderSide.merge].

Two sides can be merged if one or both are zero-width with [BorderStyle.none], or if they both have the same color and style.

### lerp

```dart
BorderSide lerp(BorderSide a, BorderSide b, double t)
```

Linearly interpolate between two border sides.

{@macro dart.ui.shadow.lerp}

### merge

```dart
BorderSide merge(BorderSide a, BorderSide b)
```

Creates a [BorderSide] that represents the addition of the two given [BorderSide]s.

It is only valid to call this if [canMerge] returns true for the two sides.

If one of the sides is zero-width with [BorderStyle.none], then the other side is return as-is. If both of the sides are zero-width with [BorderStyle.none], then [BorderSide.none] is returned.

## 实例属性

### color
The color of this side of the border.

### strokeAlign
The relative position of the stroke on a [BorderSide] in an [OutlinedBorder] or [Border].

Values typically range from -1.0 ([strokeAlignInside], inside border, default) to 1.0 ([strokeAlignOutside], outside border), without any bound constraints (e.g., a value of -2.0 is not typical, but allowed). A value of 0 ([strokeAlignCenter]) will center the border on the edge of the widget.

When set to [strokeAlignInside], the stroke is drawn completely inside the widget. For [strokeAlignCenter] and [strokeAlignOutside], a property such as [Container.clipBehavior] can be used in an outside widget to clip it. If [Container.decoration] has a border, the container may incorporate [width] as additional padding:
- [strokeAlignInside] provides padding with full [width].
- [strokeAlignCenter] provides padding with half [width].
- [strokeAlignOutside] provides zero padding, as stroke is drawn entirely outside.

This property is not honored by [toPaint] (because the [Paint] object cannot represent it); it is intended that classes that use [BorderSide] objects implement this property when painting borders by suitably inflating or deflating their regions.

{@tool dartpad}
This example shows an animation of how [strokeAlign] affects the drawing when applied to borders of various shapes.

** See code in examples/api/lib/painting/borders/border_side.stroke_align.0.dart **
{@end-tool}

### strokeInset
no setter
Get the amount of the stroke width that lies inside of the [BorderSide].

For example, this will return the [width] for a [strokeAlign] of -1, half the [width] for a [strokeAlign] of 0, and 0 for a [strokeAlign] of 1.

### strokeOffset
no setter
The offset of the stroke, taking into account the stroke alignment.

For example, this will return the negative [width] of the stroke for a [strokeAlign] of -1, 0 for a [strokeAlign] of 0, and the [width] for a [strokeAlign] of -1.

### strokeOutset
no setter
Get the amount of the stroke width that lies outside of the [BorderSide].

For example, this will return 0 for a [strokeAlign] of -1, half the [width] for a [strokeAlign] of 0, and the [width] for a [strokeAlign] of 1.

### style
The style of this side of the border.

To omit a side, set [style] to [BorderStyle.none]. This skips painting the border, but the border still has a [width].

### width
The width of this side of the border, in logical pixels.

Setting width to 0.0 will result in a hairline border. This means that the border will have the width of one physical pixel. Hairline rendering takes shortcuts when the path overlaps a pixel more than once. This means that it will render faster than otherwise, but it might double-hit pixels, giving it a slightly darker/lighter result.

To omit the border entirely, set the [style] to [BorderStyle.none].

## 实例方法

### copyWith

```dart
BorderSide copyWith({
  Color? color,
  double? width,
  BorderStyle? style,
  double? strokeAlign,
})
```

Creates a copy of this border but with the given fields replaced with the new values.

### scale

```dart
BorderSide scale(double t)
```

Creates a copy of this border side description but with the width scaled by the factor `t`.

The `t` argument represents the multiplicand, or the position on the timeline for an interpolation from nothing to `this`, with 0.0 meaning that the object returned should be the nil variant of this object, 1.0 meaning that no change should be applied, returning `this` (or something equivalent to `this`), and other values meaning that the object should be multiplied by `t`. Negative values are treated like zero.

Since a zero width is normally painted as a hairline width rather than no border at all, the zero factor is special-cased to instead change the style to [BorderStyle.none].

Values for `t` are usually obtained from an [Animation<double>], such as an [AnimationController].

### toPaint

```dart
Paint toPaint()
```

Create a [Paint] object that, if used to stroke a line, will draw the line in this border's style.

The [strokeAlign] property is not reflected in the [Paint]; consumers must implement that directly by inflating or deflating their region appropriately.

Not all borders use this method to paint their border sides. For example, non-uniform rectangular [Border]s have beveled edges and so paint their border sides as filled shapes rather than using a stroke.

