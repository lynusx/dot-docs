---
title: BorderRadiusDirectional
slug: BorderRadiusDirectional-class
---

An immutable set of radii for each corner of a rectangle, but with the corners specified in a manner dependent on the writing direction.

This can be used to specify a corner radius on the leading or trailing edge of a box, so that it flips to the other side when the text alignment flips (e.g. being on the top right in English text but the top left in Arabic text).

See also:

- [BorderRadius], a variant that uses physical labels (`topLeft` and `topRight` instead of `topStart` and `topEnd`).

## 构造函数

### all

```dart
const BorderRadiusDirectional.all(Radius radius)
```

Creates a border radius where all radii are [radius].

### circular

```dart
BorderRadiusDirectional.circular(double radius)
```

Creates a border radius where all radii are [Radius.circular(radius)].

Consider using the `const` [BorderRadiusDirectional.all] constructor for better performance.

### horizontal

```dart
const BorderRadiusDirectional.horizontal({
  Radius start = Radius.zero,
  Radius end = Radius.zero,
})
```

Creates a horizontally symmetrical border radius where the start and end sides of the rectangle have the same radii.

### only

```dart
const BorderRadiusDirectional.only({
  Radius topStart = Radius.zero,
  Radius topEnd = Radius.zero,
  Radius bottomStart = Radius.zero,
  Radius bottomEnd = Radius.zero,
})
```

Creates a border radius with only the given non-zero values. The other corners will be right angles.

### vertical

```dart
const BorderRadiusDirectional.vertical({
  Radius top = Radius.zero,
  Radius bottom = Radius.zero,
})
```

Creates a vertically symmetric border radius where the top and bottom sides of the rectangle have the same radii.

## 静态属性

### zero
A border radius with all zero radii.

Consider using [BorderRadius.zero] instead, since that object has the same effect, but will be cheaper to [resolve].

## 静态方法

### lerp

```dart
BorderRadiusDirectional? lerp(
  BorderRadiusDirectional? a,
  BorderRadiusDirectional? b,
  double t,
)
```

Linearly interpolate between two [BorderRadiusDirectional] objects.

If either is null, this function interpolates from [BorderRadiusDirectional.zero].

{@macro dart.ui.shadow.lerp}

## 实例属性

### bottomEnd
The bottom-end [Radius].

### bottomStart
The bottom-start [Radius].

### topEnd
The top-end [Radius].

### topStart
The top-start [Radius].

## 操作符

### %

```dart
BorderRadiusDirectional operator %(double other)
```

override
Computes the remainder of each corner by the given factor.

### *

```dart
BorderRadiusDirectional operator *(double other)
```

override
Scales each corner of the [BorderRadiusDirectional] by the given factor.

### +

```dart
BorderRadiusDirectional operator +(BorderRadiusDirectional other)
```

Returns the sum of two [BorderRadiusDirectional] objects.

### -

```dart
BorderRadiusDirectional operator -(BorderRadiusDirectional other)
```

Returns the difference between two [BorderRadiusDirectional] objects.

### -

```dart
BorderRadiusDirectional operator -()
```

override
Returns the [BorderRadiusDirectional] object with each corner negated.

This is the same as multiplying the object by -1.0.

### /

```dart
BorderRadiusDirectional operator /(double other)
```

override
Divides each corner of the [BorderRadiusDirectional] by the given factor.

### ~/

```dart
BorderRadiusDirectional operator ~/(double other)
```

override
Integer divides each corner of the [BorderRadiusDirectional] by the given factor.

