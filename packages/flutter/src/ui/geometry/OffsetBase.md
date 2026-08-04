---
title: OffsetBase
slug: OffsetBase-class
---

Base class for [Size] and [Offset], which are both ways to describe a distance as a two-dimensional axis-aligned vector.

## 构造函数

### new

```dart
const OffsetBase(double _dx, double _dy)
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

The first argument sets the horizontal component, and the second the vertical component.

## 实例属性

### isFinite
no setter
Whether both components are finite (neither infinite nor NaN).

See also:

- [isInfinite], which returns true if either component is equal to positive infinity.

### isInfinite
no setter
Returns true if either component is [double.infinity], and false if both are finite (or negative infinity, or NaN).

This is different than comparing for equality with an instance that has _both_ components set to [double.infinity].

See also:

- [isFinite], which is true if both components are finite (and not NaN).

## 操作符

### <

```dart
bool operator <(OffsetBase other)
```

Less-than operator. Compares an [Offset] or [Size] to another [Offset] or [Size], and returns true if both the horizontal and vertical values of the left-hand-side operand are smaller than the horizontal and vertical values of the right-hand-side operand respectively. Returns false otherwise.

This is a partial ordering. It is possible for two values to be neither less, nor greater than, nor equal to, another.

### <=

```dart
bool operator <=(OffsetBase other)
```

Less-than-or-equal-to operator. Compares an [Offset] or [Size] to another [Offset] or [Size], and returns true if both the horizontal and vertical values of the left-hand-side operand are smaller than or equal to the horizontal and vertical values of the right-hand-side operand respectively. Returns false otherwise.

This is a partial ordering. It is possible for two values to be neither less, nor greater than, nor equal to, another.

### ==

```dart
bool operator ==(Object other)
```

override
Equality operator. Compares an [Offset] or [Size] to another [Offset] or [Size], and returns true if the horizontal and vertical values of the left-hand-side operand are equal to the horizontal and vertical values of the right-hand-side operand respectively. Returns false otherwise.

### >

```dart
bool operator >(OffsetBase other)
```

Greater-than operator. Compares an [Offset] or [Size] to another [Offset] or [Size], and returns true if both the horizontal and vertical values of the left-hand-side operand are bigger than the horizontal and vertical values of the right-hand-side operand respectively. Returns false otherwise.

This is a partial ordering. It is possible for two values to be neither less, nor greater than, nor equal to, another.

### >=

```dart
bool operator >=(OffsetBase other)
```

Greater-than-or-equal-to operator. Compares an [Offset] or [Size] to another [Offset] or [Size], and returns true if both the horizontal and vertical values of the left-hand-side operand are bigger than or equal to the horizontal and vertical values of the right-hand-side operand respectively. Returns false otherwise.

This is a partial ordering. It is possible for two values to be neither less, nor greater than, nor equal to, another.

