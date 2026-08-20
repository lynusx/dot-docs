---
title: OutlineInputBorder
slug: OutlineInputBorder-class
---

Draws a rounded rectangle around an [InputDecorator]'s container.

When the input decorator's label is floating, for example because its input child has the focus, the label appears in a gap in the border outline.

The input decorator's "container" is the optionally filled area above the decorator's helper, error, and counter.

See also:

- [UnderlineInputBorder], the default [InputDecorator] border which draws a horizontal line at the bottom of the input decorator's container.
- [ShapedInputBorder], an [InputDecorator] border which draws a custom [ShapeBorder] around the input decorator's container.
- [InputDecoration], which is used to configure an [InputDecorator].

## 构造函数

### new

```dart
const OutlineInputBorder({
  BorderSide borderSide = const BorderSide(),
  BorderRadius borderRadius = const BorderRadius.all(Radius.circular(4.0)),
  double gapPadding = 4.0,
})
```

Creates a rounded rectangle outline border for an [InputDecorator].

If the [borderSide] parameter is [BorderSide.none], it will not draw a border. However, it will still define a shape (which you can see if [InputDecoration.filled] is true).

If an application does not specify a [borderSide] parameter of value [BorderSide.none], the input decorator substitutes its own, using [copyWith], based on the current theme and [InputDecorator.isFocused].

The [borderRadius] parameter defaults to a value where all four corners have a circular radius of 4.0. The corner radii must be circular, i.e. their [Radius.x] and [Radius.y] values must be the same.

See also:

- [InputDecoration.floatingLabelBehavior], which should be set to [FloatingLabelBehavior.never] when the [borderSide] is [BorderSide.none]. If left as [FloatingLabelBehavior.auto], the label will extend beyond the container as if the border were still being drawn.

## 实例属性

### borderRadius

The radii of the border's rounded rectangle corners.

The corner radii must be circular, i.e. their [Radius.x] and [Radius.y] values must be the same.

### gapPadding

Horizontal padding on either side of the border's [InputDecoration.labelText] width gap.

This value is used by the [paint] method to compute the actual gap width.

## 实例方法

### paint

```dart
void paint(
  Canvas canvas,
  Rect rect, {
  double? gapStart,
  double gapExtent = 0.0,
  double gapPercentage = 0.0,
  TextDirection? textDirection,
})
```

override
Draw a rounded rectangle around [rect] using [borderRadius].

The [borderSide] defines the line's color and weight.

The top side of the rounded rectangle may be interrupted by a single gap if [gapExtent] is non-null. In that case the gap begins at `gapStart - gapPadding` (assuming that the [textDirection] is [TextDirection.ltr]). The gap's width is `(gapPadding + gapExtent + gapPadding) * gapPercentage`.
