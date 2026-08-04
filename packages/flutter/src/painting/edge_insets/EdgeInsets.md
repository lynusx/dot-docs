---
title: EdgeInsets
slug: EdgeInsets-class
---

An immutable set of offsets in each of the four cardinal directions.

Typically used for an offset from each of the four sides of a box. For example, the padding inside a box can be represented using this class.

The [EdgeInsets] class specifies offsets in terms of visual edges, left, top, right, and bottom. These values are not affected by the [TextDirection]. To support both left-to-right and right-to-left layouts, consider using [EdgeInsetsDirectional], which is expressed in terms of _start_, top, _end_, and bottom, where start and end are resolved in terms of a [TextDirection] (typically obtained from the ambient [Directionality]).

{@tool snippet}

Here are some examples of how to create [EdgeInsets] instances:

Typical eight-pixel margin on all sides:

```dart
const EdgeInsets.all(8.0)
```
{@end-tool}
{@tool snippet}

Eight pixel margin above and below, no horizontal margins:

```dart
const EdgeInsets.symmetric(vertical: 8.0)
```
{@end-tool}
{@tool snippet}

Left margin indent of 40 pixels:

```dart
const EdgeInsets.only(left: 40.0)
```
{@end-tool}

See also:

- [Padding], a widget that accepts [EdgeInsets] to describe its margins.
- [EdgeInsetsDirectional], which (for properties and arguments that accept the type [EdgeInsetsGeometry]) allows the horizontal insets to be specified in a [TextDirection]-aware manner.

## 构造函数

### all

```dart
const EdgeInsets.all(double value)
```

Creates insets where all the offsets are `value`.

{@tool snippet}

Typical eight-pixel margin on all sides:

```dart
const EdgeInsets.all(8.0)
```
{@end-tool}

### fromLTRB

```dart
const EdgeInsets.fromLTRB(
  double left,
  double top,
  double right,
  double bottom,
)
```

Creates insets from offsets from the left, top, right, and bottom.

### fromViewPadding

```dart
EdgeInsets.fromViewPadding(ui.ViewPadding padding, double devicePixelRatio)
```

Creates insets that match the given view padding.

If you need the current system padding or view insets in the context of a widget, consider using [MediaQuery.paddingOf] to obtain these values rather than using the value from a [FlutterView] directly, so that you get notified of changes.

### fromWindowPadding

```dart
EdgeInsets.fromWindowPadding(ui.ViewPadding padding, double devicePixelRatio)
```

Deprecated. Will be removed in a future version of Flutter.

Use [EdgeInsets.fromViewPadding] instead.

### only

```dart
const EdgeInsets.only({
  double left = 0.0,
  double top = 0.0,
  double right = 0.0,
  double bottom = 0.0,
})
```

Creates insets with only the given values non-zero.

{@tool snippet}

Left margin indent of 40 pixels:

```dart
const EdgeInsets.only(left: 40.0)
```
{@end-tool}

### symmetric

```dart
const EdgeInsets.symmetric({double vertical = 0.0, double horizontal = 0.0})
```

Creates insets with symmetrical vertical and horizontal offsets.

{@tool snippet}

Eight pixel margin above and below, no horizontal margins:

```dart
const EdgeInsets.symmetric(vertical: 8.0)
```
{@end-tool}

## 静态属性

### zero
An [EdgeInsets] with zero offsets in each direction.

## 静态方法

### lerp

```dart
EdgeInsets? lerp(EdgeInsets? a, EdgeInsets? b, double t)
```

Linearly interpolate between two [EdgeInsets].

If either is null, this function interpolates from [EdgeInsets.zero].

{@macro dart.ui.shadow.lerp}

## 实例属性

### bottom
The offset from the bottom.

### bottomLeft
no setter
An Offset describing the vector from the bottom left of a rectangle to the bottom left of that rectangle inset by this object.

### bottomRight
no setter
An Offset describing the vector from the bottom right of a rectangle to the bottom right of that rectangle inset by this object.

### flipped
override
no setter
An [EdgeInsets] with top and bottom as well as left and right flipped.

### left
The offset from the left.

### right
The offset from the right.

### top
The offset from the top.

### topLeft
no setter
An Offset describing the vector from the top left of a rectangle to the top left of that rectangle inset by this object.

### topRight
no setter
An Offset describing the vector from the top right of a rectangle to the top right of that rectangle inset by this object.

## 实例方法

### copyWith

```dart
EdgeInsets copyWith({
  double? left,
  double? top,
  double? right,
  double? bottom,
})
```

Creates a copy of this EdgeInsets but with the given fields replaced with the new values.

### deflateRRect

```dart
RRect deflateRRect(RRect rect)
```

Returns a new [RRect] shrunk by this [EdgeInsets], decreasing each corner's radius by the corresponding per-axis inset amounts (clamped at zero).

The resulting rectangle's left, top, right, and bottom edges are moved inward by the corresponding inset values. Each corner radius is also reduced by the corresponding inset values on both axes, maintaining the corner shape while scaling appropriately to the new size.

Corner radii are adjusted per-axis and clamped to be non-negative. For example, the top-left corner radius is reduced by [left] horizontally and [top] vertically. If either resulting dimension would be negative, the radius is clamped to zero in that direction.

See also:

- [inflateRRect], to inflate an [RRect] rather than deflating it.
- [deflateRect], to deflate a [Rect] rather than an [RRect].
- [BorderRadius], which is used to define the corner radii of an [RRect].

### deflateRect

```dart
Rect deflateRect(Rect rect)
```

Returns a new rect that is smaller than the given rect in each direction by the amount of inset in each direction. Specifically, the left edge of the rect is moved right by [left], the top edge of the rect is moved down by [top], the right edge of the rect is moved left by [right], and the bottom edge of the rect is moved up by [bottom].

If the argument's [Rect.size] is smaller than [collapsedSize], then the resulting rectangle will have negative dimensions.

See also:

- [deflateSize], to deflate a [Size] rather than a [Rect].
- [inflateRect], to inflate a [Rect] rather than deflating it.

### inflateRRect

```dart
RRect inflateRRect(RRect rect)
```

Returns a new [RRect] expanded by this [EdgeInsets], increasing each corner's radius by the corresponding per-axis inset amounts (clamped at zero).

The resulting rectangle's left, top, right, and bottom edges are moved outward by the corresponding inset values. Each corner radius is also expanded by the corresponding inset values on both axes, ensuring that the corner shape is preserved while scaling appropriately.

Corner radii are adjusted per-axis and clamped to be non-negative. For example, the top-left corner radius is expanded by [left] horizontally and [top] vertically.

See also:

- [deflateRRect], to deflate an [RRect] rather than inflating it.
- [inflateRect], to inflate a [Rect] rather than an [RRect].
- [BorderRadius], which is used to define the corner radii of an [RRect].

### inflateRect

```dart
Rect inflateRect(Rect rect)
```

Returns a new rect that is bigger than the given rect in each direction by the amount of inset in each direction. Specifically, the left edge of the rect is moved left by [left], the top edge of the rect is moved up by [top], the right edge of the rect is moved right by [right], and the bottom edge of the rect is moved down by [bottom].

See also:

- [inflateSize], to inflate a [Size] rather than a [Rect].
- [deflateRect], to deflate a [Rect] rather than inflating it.

## 操作符

### %

```dart
EdgeInsets operator %(double other)
```

override
Computes the remainder in each dimension by the given factor.

### *

```dart
EdgeInsets operator *(double other)
```

override
Scales the [EdgeInsets] in each dimension by the given factor.

### +

```dart
EdgeInsets operator +(EdgeInsets other)
```

Returns the sum of two [EdgeInsets].

### -

```dart
EdgeInsets operator -(EdgeInsets other)
```

Returns the difference between two [EdgeInsets].

### -

```dart
EdgeInsets operator -()
```

override
Returns the [EdgeInsets] object with each dimension negated.

This is the same as multiplying the object by -1.0.

### /

```dart
EdgeInsets operator /(double other)
```

override
Divides the [EdgeInsets] in each dimension by the given factor.

### ~/

```dart
EdgeInsets operator ~/(double other)
```

override
Integer divides the [EdgeInsets] in each dimension by the given factor.

