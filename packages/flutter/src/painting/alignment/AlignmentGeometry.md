---
title: AlignmentGeometry
slug: AlignmentGeometry-class
---

Base class for [Alignment] that allows for text-direction aware resolution.

A property or argument of this type accepts classes created either with [Alignment] and its variants, or [AlignmentDirectional.new].

To convert an [AlignmentGeometry] object of indeterminate type into an [Alignment] object, call the [resolve] method.

## 构造函数

### new

```dart
const AlignmentGeometry()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

### directional

```dart
const AlignmentGeometry.directional(double start, double y)
```

Creates a directional alignment, or [AlignmentDirectional].

### xy

```dart
const AlignmentGeometry.xy(double x, double y)
```

Creates an [Alignment].

## 静态属性

### bottomCenter
The center point along the bottom edge.

See also:

- [Alignment.bottomCenter], which is the same thing.

### bottomEnd
The bottom corner on the "end" edge.

{@macro flutter.painting.alignment.directional.end}

See also:

- [AlignmentDirectional.bottomEnd], which is the same thing.

### bottomLeft
The bottom left corner.

See also:

- [Alignment.bottomLeft], which is the same thing.

### bottomRight
The bottom right corner.

See also:

- [Alignment.bottomRight], which is the same thing.

### bottomStart
The bottom corner on the "start" edge.

{@macro flutter.painting.alignment.directional.start}

See also:

- [AlignmentDirectional.bottomStart], which is the same thing.

### center
The center point, both horizontally and vertically.

See also:

- [Alignment.center], which is the same thing.

### centerEnd
The center point along the "end" edge.

{@macro flutter.painting.alignment.directional.end}

See also:

- [AlignmentDirectional.centerEnd], which is the same thing.

### centerLeft
The center point along the left edge.

See also:

- [Alignment.centerLeft], which is the same thing.

### centerRight
The center point along the right edge.

See also:

- [Alignment.centerRight], which is the same thing.

### centerStart
The center point along the "start" edge.

{@macro flutter.painting.alignment.directional.start}

See also:

- [AlignmentDirectional.centerStart], which is the same thing.

### topCenter
The center point along the top edge.

See also:

- [Alignment.topCenter], which is the same thing.

### topEnd
The top corner on the "end" edge.

{@template flutter.painting.alignment.directional.end}
This can be used to indicate an offset from the right in [TextDirection.ltr] text and an offset from the left in [TextDirection.rtl] text without having to be aware of the current text direction.
{@endtemplate}

See also:

- [AlignmentDirectional.topEnd], which is the same thing.

### topLeft
The top left corner.

See also:

- [Alignment.topLeft], which is the same thing.

### topRight
The top right corner.

See also:

- [Alignment.topRight], which is the same thing.

### topStart
The top corner on the "start" edge.

{@template flutter.painting.alignment.directional.start}
This can be used to indicate an offset from the left in [TextDirection.ltr] text and an offset from the right in [TextDirection.rtl] text without having to be aware of the current text direction.
{@endtemplate}

See also:

- [AlignmentDirectional.topStart], which is the same thing.

## 静态方法

### lerp

```dart
AlignmentGeometry? lerp(
  AlignmentGeometry? a,
  AlignmentGeometry? b,
  double t,
)
```

Linearly interpolate between two [AlignmentGeometry] objects.

If either is null, this function interpolates from [Alignment.center], and the result is an object of the same type as the non-null argument.

If [lerp] is applied to two objects of the same type ([Alignment] or [AlignmentDirectional]), an object of that type will be returned (though this is not reflected in the type system). Otherwise, an object representing a combination of both is returned. That object can be turned into a concrete [Alignment] using [resolve].

{@macro dart.ui.shadow.lerp}

## 实例方法

### add

```dart
AlignmentGeometry add(AlignmentGeometry other)
```

Returns the sum of two [AlignmentGeometry] objects.

If you know you are adding two [Alignment] or two [AlignmentDirectional] objects, consider using the `+` operator instead, which always returns an object of the same type as the operands, and is typed accordingly.

If [add] is applied to two objects of the same type ([Alignment] or [AlignmentDirectional]), an object of that type will be returned (though this is not reflected in the type system). Otherwise, an object representing a combination of both is returned. That object can be turned into a concrete [Alignment] using [resolve].

### resolve

```dart
Alignment resolve(TextDirection? direction)
```

Convert this instance into an [Alignment], which uses literal coordinates (the `x` coordinate being explicitly a distance from the left).

See also:

- [Alignment], for which this is a no-op (returns itself).
- [AlignmentDirectional], which flips the horizontal direction based on the `direction` argument.

## 操作符

### %

```dart
AlignmentGeometry operator %(double other)
```

Computes the remainder in each dimension by the given factor.

This operator returns an object of the same type as the operand.

### *

```dart
AlignmentGeometry operator *(double other)
```

Scales the [AlignmentGeometry] object in each dimension by the given factor.

This operator returns an object of the same type as the operand.

### -

```dart
AlignmentGeometry operator -()
```

Returns the negation of the given [AlignmentGeometry] object.

This is the same as multiplying the object by -1.0.

This operator returns an object of the same type as the operand.

### /

```dart
AlignmentGeometry operator /(double other)
```

Divides the [AlignmentGeometry] object in each dimension by the given factor.

This operator returns an object of the same type as the operand.

### ~/

```dart
AlignmentGeometry operator ~/(double other)
```

Integer divides the [AlignmentGeometry] object in each dimension by the given factor.

This operator returns an object of the same type as the operand.

