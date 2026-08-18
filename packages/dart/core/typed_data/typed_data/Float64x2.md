---
title: Float64x2
slug: Float64x2-class
---

Float64x2 immutable value type and operations.

Float64x2 stores 2 64-bit floating point values in "lanes". The lanes are "x" and "y" respectively.

It is a compile-time error for a class to attempt to extend or implement `Float64x2`.

## 构造函数

### fromFloat32x4

```dart
Float64x2.fromFloat32x4(Float32x4 v)
```

Uses the "x" and "y" lanes from [v].

## 实例属性

### signMask

no setter
Extract the sign bits from each lane return them in the first 2 bits. "x" lane is bit 0. "y" lane is bit 1.

### x

no setter
Extracted x value.

### y

no setter
Extracted y value.

## 实例方法

### abs

```dart
Float64x2 abs()
```

The lane-wise absolute value of this [Float64x2].

### clamp

```dart
Float64x2 clamp(Float64x2 lowerLimit, Float64x2 upperLimit)
```

Lane-wise clamp this [Float64x2] to be in the range [lowerLimit]-[upperLimit].

### max

```dart
Float64x2 max(Float64x2 other)
```

The lane-wise maximum value in this [Float64x2] or [other].

### min

```dart
Float64x2 min(Float64x2 other)
```

The lane-wise minimum value in this [Float64x2] or [other].

### scale

```dart
Float64x2 scale(double s)
```

Returns a copy of this [Float64x2] each lane being scaled by [s]. Equivalent to this * new Float64x2.splat(s)

### sqrt

```dart
Float64x2 sqrt()
```

The lane-wise square root of this [Float64x2].

### withX

```dart
Float64x2 withX(double x)
```

Returns a new [Float64x2] copied from this [Float64x2] with a new x value.

### withY

```dart
Float64x2 withY(double y)
```

Returns a new [Float64x2] copied from this [Float64x2] with a new y value.

## 操作符

### *

```dart
Float64x2 operator *(Float64x2 other)
```

Multiplication operator.

### +

```dart
Float64x2 operator +(Float64x2 other)
```

Addition operator.

### -

```dart
Float64x2 operator -()
```

Negate operator.

### -

```dart
Float64x2 operator -(Float64x2 other)
```

Subtraction operator.

### /

```dart
Float64x2 operator /(Float64x2 other)
```

Division operator.
