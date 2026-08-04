---
title: BorderRadiusGeometry
slug: BorderRadiusGeometry-class
---

Base class for [BorderRadius] that allows for text-direction aware resolution.

A property or argument of this type accepts classes created either with [ BorderRadius.only] and its variants, or [BorderRadiusDirectional.only] and its variants.

To convert a [BorderRadiusGeometry] object of indeterminate type into a [BorderRadius] object, call the [resolve] method.

## 构造函数

### new

```dart
const BorderRadiusGeometry()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

### all

```dart
const BorderRadiusGeometry.all(Radius radius)
```

Creates a [BorderRadius] where all radii are `radius`.

### circular

```dart
BorderRadiusGeometry.circular(double radius)
```

Creates a [BorderRadius] where all radii are [Radius.circular(radius)].

Consider using the `const` [BorderRadiusGeometry.all] constructor for better performance.

### directional

```dart
const BorderRadiusGeometry.directional({
  Radius topStart,
  Radius topEnd,
  Radius bottomStart,
  Radius bottomEnd,
})
```

Creates a [BorderRadiusDirectional] with only the given non-zero values.

The other corners will be right angles.

### horizontal

```dart
BorderRadiusGeometry.horizontal({
  Radius? left,
  Radius? right,
  Radius? start,
  Radius? end,
})
```

Creates a horizontally symmetrical border radius.

Utilizing the `left` and `right` properties will return a [BorderRadius], while `start` and `end` will yield a [BorderRadiusDirectional]. These properties cannot be used interchangeably.

### only

```dart
const BorderRadiusGeometry.only({
  Radius topLeft,
  Radius topRight,
  Radius bottomLeft,
  Radius bottomRight,
})
```

Creates a [BorderRadius] with only the given non-zero values.

The other corners will be right angles.

### vertical

```dart
const BorderRadiusGeometry.vertical({Radius top, Radius bottom})
```

Creates a vertically symmetric [BorderRadius] where the top and bottom sides of the rectangle have the same radii.

## 静态属性

### zero
A [BorderRadius] with all zero radii.

## 静态方法

### lerp

```dart
BorderRadiusGeometry? lerp(
  BorderRadiusGeometry? a,
  BorderRadiusGeometry? b,
  double t,
)
```

Linearly interpolate between two [BorderRadiusGeometry] objects.

If either is null, this function interpolates from [BorderRadius.zero], and the result is an object of the same type as the non-null argument. (If both are null, this returns null.)

If [lerp] is applied to two objects of the same type ([BorderRadius] or [BorderRadiusDirectional]), an object of that type will be returned (though this is not reflected in the type system). Otherwise, an object representing a combination of both is returned. That object can be turned into a concrete [BorderRadius] using [resolve].

{@macro dart.ui.shadow.lerp}

## 实例方法

### add

```dart
BorderRadiusGeometry add(BorderRadiusGeometry other)
```

Returns the sum of two [BorderRadiusGeometry] objects.

If you know you are adding two [BorderRadius] or two [BorderRadiusDirectional] objects, consider using the `+` operator instead, which always returns an object of the same type as the operands, and is typed accordingly.

If [add] is applied to two objects of the same type ([BorderRadius] or [BorderRadiusDirectional]), an object of that type will be returned (though this is not reflected in the type system). Otherwise, an object representing a combination of both is returned. That object can be turned into a concrete [BorderRadius] using [resolve].

### resolve

```dart
BorderRadius resolve(TextDirection? direction)
```

Convert this instance into a [BorderRadius], so that the radii are expressed for specific physical corners (top-left, top-right, etc) rather than in a direction-dependent manner.

See also:

- [BorderRadius], for which this is a no-op (returns itself).
- [BorderRadiusDirectional], which flips the horizontal direction based on the `direction` argument.

### subtract

```dart
BorderRadiusGeometry subtract(BorderRadiusGeometry other)
```

Returns the difference between two [BorderRadiusGeometry] objects.

If you know you are applying this to two [BorderRadius] or two [BorderRadiusDirectional] objects, consider using the binary infix `-` operator instead, which always returns an object of the same type as the operands, and is typed accordingly.

If [subtract] is applied to two objects of the same type ([BorderRadius] or [BorderRadiusDirectional]), an object of that type will be returned (though this is not reflected in the type system). Otherwise, an object representing a combination of both is returned. That object can be turned into a concrete [BorderRadius] using [resolve].

This method returns the same result as [add] applied to the result of negating the argument (using the prefix unary `-` operator or multiplying the argument by -1.0 using the `*` operator).

## 操作符

### %

```dart
BorderRadiusGeometry operator %(double other)
```

Computes the remainder of each corner by the given factor.

This operator returns an object of the same type as the operand.

This operator may have unexpected results when applied to a mixture of [BorderRadius] and [BorderRadiusDirectional] objects.

### *

```dart
BorderRadiusGeometry operator *(double other)
```

Scales the [BorderRadiusGeometry] object's corners by the given factor.

This operator returns an object of the same type as the operand.

### -

```dart
BorderRadiusGeometry operator -()
```

Returns the [BorderRadiusGeometry] object with each corner radius negated.

This is the same as multiplying the object by -1.0.

This operator returns an object of the same type as the operand.

### /

```dart
BorderRadiusGeometry operator /(double other)
```

Divides the [BorderRadiusGeometry] object's corners by the given factor.

This operator returns an object of the same type as the operand.

### ~/

```dart
BorderRadiusGeometry operator ~/(double other)
```

Integer divides the [BorderRadiusGeometry] object's corners by the given factor.

This operator returns an object of the same type as the operand.

This operator may have unexpected results when applied to a mixture of [BorderRadius] and [BorderRadiusDirectional] objects.

