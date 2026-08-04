---
title: BorderDirectional
slug: BorderDirectional-class
---

A border of a box, comprised of four sides, the lateral sides of which flip over based on the reading direction.

The lateral sides are called [start] and [end]. When painted in left-to-right environments, the [start] side will be painted on the left and the [end] side on the right; in right-to-left environments, it is the reverse. The other two sides are [top] and [bottom].

The sides are represented by [BorderSide] objects.

If the [start] and [end] sides are the same, then it is slightly more efficient to use a [Border] object rather than a [BorderDirectional] object.

See also:

- [BoxDecoration], which uses this class to describe its edge decoration.
- [BorderSide], which is used to describe each side of the box.
- [Theme], from the material layer, which can be queried to obtain appropriate colors to use for borders in a [MaterialApp], as shown in the "divider" sample above.
- <https://pub.dev/packages/non_uniform_border>, a package that implements a Non-Uniform Border on ShapeBorder, which is used by Material Design buttons and other widgets, under the "shape" field.

## 构造函数

### new

```dart
const BorderDirectional({
  BorderSide top = BorderSide.none,
  BorderSide start = BorderSide.none,
  BorderSide end = BorderSide.none,
  BorderSide bottom = BorderSide.none,
})
```

Creates a border.

The [start] and [end] sides represent the horizontal sides; the start side is on the leading edge given the reading direction, and the end side is on the trailing edge. They are resolved during [paint].

All the sides of the border default to [BorderSide.none].

## 静态方法

### lerp

```dart
BorderDirectional? lerp(
  BorderDirectional? a,
  BorderDirectional? b,
  double t,
)
```

Linearly interpolate between two borders.

If a border is null, it is treated as having four [BorderSide.none] borders.

{@macro dart.ui.shadow.lerp}

### merge

```dart
BorderDirectional merge(BorderDirectional a, BorderDirectional b)
```

Creates a [BorderDirectional] that represents the addition of the two given [BorderDirectional]s.

It is only valid to call this if [BorderSide.canMerge] returns true for the pairwise combination of each side on both [BorderDirectional]s.

## 实例属性

### end
The end side of this border.

This is the side on the right in left-to-right text and on the left in right-to-left text.

See also:

- [TextDirection], which is used to describe the reading direction.

### start
The start side of this border.

This is the side on the left in left-to-right text and on the right in right-to-left text.

See also:

- [TextDirection], which is used to describe the reading direction.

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

Uniform borders are more efficient to paint than more complex borders.

You can provide a [BoxShape] to draw the border on. If the `shape` in [BoxShape.circle], there is the requirement that the border [isUniform].

If you specify a rectangular box shape ([BoxShape.rectangle]), then you may specify a [BorderRadius]. If a `borderRadius` is specified, there is the requirement that the border [isUniform].

The [getInnerPath] and [getOuterPath] methods do not know about the `shape` and `borderRadius` arguments.

The `textDirection` argument is used to determine which of [start] and [end] map to the left and right. For [TextDirection.ltr], the [start] is the left and the [end] is the right; for [TextDirection.rtl], it is the reverse.

See also:

- [paintBorder], which is used if the border has non-uniform colors or styles and no borderRadius.

