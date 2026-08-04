---
title: EdgeInsetsGeometry
slug: EdgeInsetsGeometry-class
---

Base class for [EdgeInsets] that allows for text-direction aware resolution.

A property or argument of this type accepts classes created either with [ EdgeInsets.fromLTRB] and its variants, or [ EdgeInsetsDirectional.fromSTEB] and its variants.

To convert an [EdgeInsetsGeometry] object of indeterminate type into a [EdgeInsets] object, call the [resolve] method.

See also:

- [Padding], a widget that describes margins using [EdgeInsetsGeometry].

## 构造函数

### new

```dart
const EdgeInsetsGeometry()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

### all

```dart
const EdgeInsetsGeometry.all(double value)
```

Creates insets where all the offsets are `value`.

### directional

```dart
const EdgeInsetsGeometry.directional({
  double start,
  double end,
  double top,
  double bottom,
})
```

Creates [EdgeInsetsDirectional] with only the given values non-zero.

### fromLTRB

```dart
const EdgeInsetsGeometry.fromLTRB(
  double left,
  double top,
  double right,
  double bottom,
)
```

Creates [EdgeInsets] from offsets from the left, top, right, and bottom.

### fromSTEB

```dart
const EdgeInsetsGeometry.fromSTEB(
  double start,
  double top,
  double end,
  double bottom,
)
```

Creates [EdgeInsetsDirectional] from offsets from the start, top, end, and bottom.

### fromViewPadding

```dart
EdgeInsetsGeometry.fromViewPadding(
  ui.ViewPadding padding,
  double devicePixelRatio,
)
```

Creates [EdgeInsets] that match the given view padding.

If you need the current system padding or view insets in the context of a widget, consider using [MediaQuery.paddingOf] to obtain these values rather than using the value from a [FlutterView] directly, so that you get notified of changes.

### only

```dart
const EdgeInsetsGeometry.only({
  double left,
  double right,
  double top,
  double bottom,
})
```

Creates [EdgeInsets] with only the given values non-zero.

### symmetric

```dart
const EdgeInsetsGeometry.symmetric({double vertical, double horizontal})
```

Creates [EdgeInsets] with symmetrical vertical and horizontal offsets.

## 静态属性

### infinity
An [EdgeInsetsGeometry] with infinite offsets in each direction.

Can be used as an infinite upper bound for [clamp].

### zero
An [EdgeInsets] with zero offsets in each direction.

## 静态方法

### lerp

```dart
EdgeInsetsGeometry? lerp(
  EdgeInsetsGeometry? a,
  EdgeInsetsGeometry? b,
  double t,
)
```

Linearly interpolate between two [EdgeInsetsGeometry] objects.

If either is null, this function interpolates from [EdgeInsets.zero], and the result is an object of the same type as the non-null argument.

If [lerp] is applied to two objects of the same type ([EdgeInsets] or [EdgeInsetsDirectional]), an object of that type will be returned (though this is not reflected in the type system). Otherwise, an object representing a combination of both is returned. That object can be turned into a concrete [EdgeInsets] using [resolve].

{@macro dart.ui.shadow.lerp}

## 实例属性

### collapsedSize
no setter
The size that this [EdgeInsets] would occupy with an empty interior.

### flipped
no setter
An [EdgeInsetsGeometry] with top and bottom, left and right, and start and end flipped.

### horizontal
no setter
The total offset in the horizontal direction.

### isNonNegative
no setter
Whether every dimension is non-negative.

### vertical
no setter
The total offset in the vertical direction.

## 实例方法

### add

```dart
EdgeInsetsGeometry add(EdgeInsetsGeometry other)
```

Returns the sum of two [EdgeInsetsGeometry] objects.

If you know you are adding two [EdgeInsets] or two [EdgeInsetsDirectional] objects, consider using the `+` operator instead, which always returns an object of the same type as the operands, and is typed accordingly.

If [add] is applied to two objects of the same type ([EdgeInsets] or [EdgeInsetsDirectional]), an object of that type will be returned (though this is not reflected in the type system). Otherwise, an object representing a combination of both is returned. That object can be turned into a concrete [EdgeInsets] using [resolve].

### along

```dart
double along(Axis axis)
```

The total offset in the given direction.

### clamp

```dart
EdgeInsetsGeometry clamp(
  EdgeInsetsGeometry min,
  EdgeInsetsGeometry max,
)
```

Returns a new [EdgeInsetsGeometry] object with all values greater than or equal to `min`, and less than or equal to `max`.

### deflateSize

```dart
Size deflateSize(Size size)
```

Returns a new size that is smaller than the given size by the amount of inset in the horizontal and vertical directions.

If the argument is smaller than [collapsedSize], then the resulting size will have negative dimensions.

See also:

- [EdgeInsets.deflateRect], to deflate a [Rect] rather than a [Size]. (for [EdgeInsetsDirectional], requires first calling [resolve] to establish how the start and end map to the left or right).
- [inflateSize], to inflate a [Size] rather than deflating it.

### inflateSize

```dart
Size inflateSize(Size size)
```

Returns a new size that is bigger than the given size by the amount of inset in the horizontal and vertical directions.

See also:

- [EdgeInsets.inflateRect], to inflate a [Rect] rather than a [Size] (for [EdgeInsetsDirectional], requires first calling [resolve] to establish how the start and end map to the left or right).
- [deflateSize], to deflate a [Size] rather than inflating it.

### resolve

```dart
EdgeInsets resolve(TextDirection? direction)
```

Convert this instance into an [EdgeInsets], which uses literal coordinates (i.e. the `left` coordinate being explicitly a distance from the left, and the `right` coordinate being explicitly a distance from the right).

See also:

- [EdgeInsets], for which this is a no-op (returns itself).
- [EdgeInsetsDirectional], which flips the horizontal direction based on the `direction` argument.

### subtract

```dart
EdgeInsetsGeometry subtract(EdgeInsetsGeometry other)
```

Returns the difference between two [EdgeInsetsGeometry] objects.

If you know you are applying this to two [EdgeInsets] or two [EdgeInsetsDirectional] objects, consider using the binary infix `-` operator instead, which always returns an object of the same type as the operands, and is typed accordingly.

If [subtract] is applied to two objects of the same type ([EdgeInsets] or [EdgeInsetsDirectional]), an object of that type will be returned (though this is not reflected in the type system). Otherwise, an object representing a combination of both is returned. That object can be turned into a concrete [EdgeInsets] using [resolve].

This method returns the same result as [add] applied to the result of negating the argument (using the prefix unary `-` operator or multiplying the argument by -1.0 using the `*` operator).

## 操作符

### %

```dart
EdgeInsetsGeometry operator %(double other)
```

Computes the remainder in each dimension by the given factor.

This operator returns an object of the same type as the operand.

This operator may have unexpected results when applied to a mixture of [EdgeInsets] and [EdgeInsetsDirectional] objects.

### *

```dart
EdgeInsetsGeometry operator *(double other)
```

Scales the [EdgeInsetsGeometry] object in each dimension by the given factor.

This operator returns an object of the same type as the operand.

### -

```dart
EdgeInsetsGeometry operator -()
```

Returns the [EdgeInsetsGeometry] object with each dimension negated.

This is the same as multiplying the object by -1.0.

This operator returns an object of the same type as the operand.

### /

```dart
EdgeInsetsGeometry operator /(double other)
```

Divides the [EdgeInsetsGeometry] object in each dimension by the given factor.

This operator returns an object of the same type as the operand.

### ~/

```dart
EdgeInsetsGeometry operator ~/(double other)
```

Integer divides the [EdgeInsetsGeometry] object in each dimension by the given factor.

This operator returns an object of the same type as the operand.

This operator may have unexpected results when applied to a mixture of [EdgeInsets] and [EdgeInsetsDirectional] objects.

