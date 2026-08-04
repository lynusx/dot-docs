---
title: Border
slug: Border-class
---

A border of a box, comprised of four sides: top, right, bottom, left.

The sides are represented by [BorderSide] objects.

{@tool snippet}

All four borders the same, two-pixel wide solid white:

```dart
Border.all(width: 2.0, color: const Color(0xFFFFFFFF))
```
{@end-tool}
{@tool snippet}

The border for a Material Design divider:

```dart
Border(bottom: BorderSide(color: Theme.of(context).dividerColor))
```
{@end-tool}
{@tool snippet}

A 1990s-era "OK" button:

```dart
Container(
  decoration: const BoxDecoration(
    border: Border(
      top: BorderSide(color: Color(0xFFFFFFFF)),
      left: BorderSide(color: Color(0xFFFFFFFF)),
      right: BorderSide(),
      bottom: BorderSide(),
    ),
  ),
  child: Container(
    padding: const EdgeInsets.symmetric(horizontal: 20.0, vertical: 2.0),
    decoration: const BoxDecoration(
      border: Border(
        top: BorderSide(color: Color(0xFFDFDFDF)),
        left: BorderSide(color: Color(0xFFDFDFDF)),
        right: BorderSide(color: Color(0xFF7F7F7F)),
        bottom: BorderSide(color: Color(0xFF7F7F7F)),
      ),
      color: Color(0xFFBFBFBF),
    ),
    child: const Text(
      'OK',
      textAlign: TextAlign.center,
      style: TextStyle(color: Color(0xFF000000))
    ),
  ),
)
```
{@end-tool}

See also:

- [BoxDecoration], which uses this class to describe its edge decoration.
- [BorderSide], which is used to describe each side of the box.
- [Theme], from the material layer, which can be queried to obtain appropriate colors to use for borders in a [MaterialApp], as shown in the "divider" sample above.
- [paint], which explains the behavior of [BoxDecoration] parameters.
- <https://pub.dev/packages/non_uniform_border>, a package that implements a Non-Uniform Border on ShapeBorder, which is used by Material Design buttons and other widgets, under the "shape" field.

## 构造函数

### new

```dart
const Border({
  BorderSide top = BorderSide.none,
  BorderSide right = BorderSide.none,
  BorderSide bottom = BorderSide.none,
  BorderSide left = BorderSide.none,
})
```

Creates a border.

All the sides of the border default to [BorderSide.none].

### all

```dart
Border.all({
  Color color = const Color(0xFF000000),
  double width = 1.0,
  BorderStyle style = BorderStyle.solid,
  double strokeAlign = BorderSide.strokeAlignInside,
})
```

A uniform border with all sides the same color and width.

The sides default to black solid borders, one logical pixel wide.

### fromBorderSide

```dart
const Border.fromBorderSide(BorderSide side)
```

Creates a border whose sides are all the same.

### symmetric

```dart
const Border.symmetric({
  BorderSide vertical = BorderSide.none,
  BorderSide horizontal = BorderSide.none,
})
```

Creates a border with symmetrical vertical and horizontal sides.

The `vertical` argument applies to the [left] and [right] sides, and the `horizontal` argument applies to the [top] and [bottom] sides.

All arguments default to [BorderSide.none].

## 静态方法

### lerp

```dart
Border? lerp(Border? a, Border? b, double t)
```

Linearly interpolate between two borders.

If a border is null, it is treated as having four [BorderSide.none] borders.

{@macro dart.ui.shadow.lerp}

### merge

```dart
Border merge(Border a, Border b)
```

Creates a [Border] that represents the addition of the two given [Border]s.

It is only valid to call this if [BorderSide.canMerge] returns true for the pairwise combination of each side on both [Border]s.

## 实例属性

### left
The left side of this border.

### right
The right side of this border.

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

Uniform borders and non-uniform borders with similar colors and styles are more efficient to paint than more complex borders.

You can provide a [BoxShape] to draw the border on. If the `shape` in [BoxShape.circle], there is the requirement that the border has uniform color and style.

If you specify a rectangular box shape ([BoxShape.rectangle]), then you may specify a [BorderRadius]. If a `borderRadius` is specified, there is the requirement that the border has uniform color and style.

The [getInnerPath] and [getOuterPath] methods do not know about the `shape` and `borderRadius` arguments.

The `textDirection` argument is not used by this paint method.

See also:

- [paintBorder], which is used if the border has non-uniform colors or styles and no borderRadius.
- <https://pub.dev/packages/non_uniform_border>, a package that implements a Non-Uniform Border on ShapeBorder, which is used by Material Design buttons and other widgets, under the "shape" field.

