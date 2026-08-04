---
title: BorderRadius
slug: BorderRadius-class
---

An immutable set of radii for each corner of a rectangle.

Used by [BoxDecoration] when the shape is a [BoxShape.rectangle].

The [BorderRadius] class specifies offsets in terms of visual corners, e.g. [topLeft]. These values are not affected by the [TextDirection]. To support both left-to-right and right-to-left layouts, consider using [BorderRadiusDirectional], which is expressed in terms that are relative to a [TextDirection] (typically obtained from the ambient [Directionality]).

## 构造函数

### all

```dart
const BorderRadius.all(Radius radius)
```

Creates a border radius where all radii are [radius].

### circular

```dart
BorderRadius.circular(double radius)
```

Creates a border radius where all radii are [Radius.circular(radius)].

Consider using the `const` [BorderRadius.all] constructor for better performance.

### horizontal

```dart
const BorderRadius.horizontal({
  Radius left = Radius.zero,
  Radius right = Radius.zero,
})
```

Creates a horizontally symmetrical border radius where the left and right sides of the rectangle have the same radii.

### only

```dart
const BorderRadius.only({
  Radius topLeft = Radius.zero,
  Radius topRight = Radius.zero,
  Radius bottomLeft = Radius.zero,
  Radius bottomRight = Radius.zero,
})
```

Creates a border radius with only the given non-zero values. The other corners will be right angles.

### vertical

```dart
const BorderRadius.vertical({
  Radius top = Radius.zero,
  Radius bottom = Radius.zero,
})
```

Creates a vertically symmetric border radius where the top and bottom sides of the rectangle have the same radii.

## 静态属性

### zero
A border radius with all zero radii.

## 静态方法

### lerp

```dart
BorderRadius? lerp(BorderRadius? a, BorderRadius? b, double t)
```

Linearly interpolate between two [BorderRadius] objects.

If either is null, this function interpolates from [BorderRadius.zero].

{@macro dart.ui.shadow.lerp}

## 实例属性

### bottomLeft
The bottom-left [Radius].

### bottomRight
The bottom-right [Radius].

### topLeft
The top-left [Radius].

### topRight
The top-right [Radius].

## 实例方法

### copyWith

```dart
BorderRadius copyWith({
  Radius? topLeft,
  Radius? topRight,
  Radius? bottomLeft,
  Radius? bottomRight,
})
```

Returns a copy of this BorderRadius with the given fields replaced with the new values.

### toRRect

```dart
RRect toRRect(Rect rect)
```

Creates an [RRect] from the current border radius and a [Rect].

If any of the radii have negative values in x or y, those values will be clamped to zero in order to produce a valid [RRect].

### toRSuperellipse

```dart
RSuperellipse toRSuperellipse(Rect rect)
```

Creates an [RSuperellipse] from the current border radius and a [Rect].

If any of the radii have negative values in x or y, those values will be clamped to zero in order to produce a valid [RRect].

## 操作符

### %

```dart
BorderRadius operator %(double other)
```

override
Computes the remainder of each corner by the given factor.

### *

```dart
BorderRadius operator *(double other)
```

override
Scales each corner of the [BorderRadius] by the given factor.

### +

```dart
BorderRadius operator +(BorderRadius other)
```

Returns the sum of two [BorderRadius] objects.

### -

```dart
BorderRadius operator -(BorderRadius other)
```

Returns the difference between two [BorderRadius] objects.

### -

```dart
BorderRadius operator -()
```

override
Returns the [BorderRadius] object with each corner negated.

This is the same as multiplying the object by -1.0.

### /

```dart
BorderRadius operator /(double other)
```

override
Divides each corner of the [BorderRadius] by the given factor.

### ~/

```dart
BorderRadius operator ~/(double other)
```

override
Integer divides each corner of the [BorderRadius] by the given factor.

