---
title: ShapedInputBorder
slug: ShapedInputBorder-class
---

Draws a custom shape around an [InputDecorator]'s container.

This border allows any [ShapeBorder] to be used as an input decorator border. This provides maximum flexibility for custom border shapes while maintaining the gap functionality for floating labels.

When the input decorator's label is floating, for example because its input child has the focus, the label appears in a gap in the border outline.

The input decorator's "container" is the optionally filled area above the decorator's helper, error, and counter.

<callout-box>

This sample shows how to use [ShapedInputBorder] with different [ShapeBorder] implementations.

{@macro material_ui.dartpad_guide}

{@example /example/lib/shaped_input_border/shaped_input_border.0.dart#body}

</callout-box>

See also:

- [OutlineInputBorder], a traditional rounded rectangle border.
- [UnderlineInputBorder], the default [InputDecorator] border which draws a horizontal line at the bottom of the input decorator's container.
- [RoundedSuperellipseBorder], which can be used with this border for iOS-style shapes.
- [InputDecoration], which is used to configure an [InputDecorator].

## 构造函数

### new

```dart
const ShapedInputBorder({
  BorderSide borderSide = const BorderSide(),
  required ShapeBorder shape,
  double gapPadding = 4.0,
})
```

Creates a shaped outline border for an [InputDecorator].

The [shape] parameter defines the custom border shape. It can be any [ShapeBorder] such as [RoundedSuperellipseBorder], [StadiumBorder], [BeveledRectangleBorder], or a custom shape.

If the [borderSide] parameter is [BorderSide.none], it will not draw a border. However, it will still define a shape (which you can see if [InputDecoration.filled] is true).

If an application does not specify a [borderSide] parameter of value [BorderSide.none], the input decorator substitutes its own, using [copyWith], based on the current theme and [InputDecorator.isFocused].

See also:

- [InputDecoration.floatingLabelBehavior], which should be set to [FloatingLabelBehavior.never] when the [borderSide] is [BorderSide.none]. If left as [FloatingLabelBehavior.auto], the label will extend beyond the container as if the border were still being drawn.

## 实例属性

### gapPadding

Horizontal padding on either side of the border's [InputDecoration.labelText] width gap.

This value is used by the [paint] method to compute the actual gap width.

### shape

The shape of the border.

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
Draw the custom shape around [rect].

The [borderSide] defines the line's color and weight.

The top side of the border may be interrupted by a single gap if [gapExtent] is non-null. In that case the gap begins at `gapStart - gapPadding` (assuming that the [textDirection] is [TextDirection.ltr]). The gap's width is `(gapPadding + gapExtent + gapPadding) * gapPercentage`.
