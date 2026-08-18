---
title: Int32x4
slug: Int32x4-class
---

Int32x4 and operations.

Int32x4 stores 4 32-bit bit-masks in "lanes". The lanes are "x", "y", "z", and "w" respectively.

## 静态属性

### xxxx

Mask passed to [shuffle] or [shuffleMix].

## 实例属性

### flagW

no setter
Extracted w value. Returns false for 0, true for any other value.

### flagX

no setter
Extracted x value. Returns false for 0, true for any other value.

### flagY

no setter
Extracted y value. Returns false for 0, true for any other value.

### flagZ

no setter
Extracted z value. Returns false for 0, true for any other value.

### signMask

no setter
Extract the top bit from each lane return them in the first 4 bits. "x" lane is bit 0. "y" lane is bit 1. "z" lane is bit 2. "w" lane is bit 3.

### w

no setter
Extract 32-bit mask from w lane.

### x

no setter
Extract 32-bit mask from x lane.

### y

no setter
Extract 32-bit mask from y lane.

### z

no setter
Extract 32-bit mask from z lane.

## 实例方法

### select

```dart
Float32x4 select(Float32x4 trueValue, Float32x4 falseValue)
```

Merge [trueValue] and [falseValue] based on this [Int32x4] bit mask: Select bit from [trueValue] when bit in this [Int32x4] is on. Select bit from [falseValue] when bit in this [Int32x4] is off.

### shuffle

```dart
Int32x4 shuffle(int mask)
```

Shuffle the lane values. [mask] must be one of the 256 shuffle constants.

### shuffleMix

```dart
Int32x4 shuffleMix(Int32x4 other, int mask)
```

Shuffle the lane values in this [Int32x4] and [other]. The returned Int32x4 will have XY lanes from this [Int32x4] and ZW lanes from [other]. Uses the same [mask] as [shuffle].

### withFlagW

```dart
Int32x4 withFlagW(bool w)
```

Returns a new [Int32x4] copied from this [Int32x4] with a new w value.

### withFlagX

```dart
Int32x4 withFlagX(bool x)
```

Returns a new [Int32x4] copied from this [Int32x4] with a new x value.

### withFlagY

```dart
Int32x4 withFlagY(bool y)
```

Returns a new [Int32x4] copied from this [Int32x4] with a new y value.

### withFlagZ

```dart
Int32x4 withFlagZ(bool z)
```

Returns a new [Int32x4] copied from this [Int32x4] with a new z value.

### withW

```dart
Int32x4 withW(int w)
```

Returns a new [Int32x4] copied from this [Int32x4] with a new w value.

### withX

```dart
Int32x4 withX(int x)
```

Returns a new [Int32x4] copied from this [Int32x4] with a new x value.

### withY

```dart
Int32x4 withY(int y)
```

Returns a new [Int32x4] copied from this [Int32x4] with a new y value.

### withZ

```dart
Int32x4 withZ(int z)
```

Returns a new [Int32x4] copied from this [Int32x4] with a new z value.

## 操作符

### &

```dart
Int32x4 operator &(Int32x4 other)
```

The bit-wise and operator.

### +

```dart
Int32x4 operator +(Int32x4 other)
```

Addition operator.

### -

```dart
Int32x4 operator -(Int32x4 other)
```

Subtraction operator.

### ^

```dart
Int32x4 operator ^(Int32x4 other)
```

The bit-wise xor operator.

### |

```dart
Int32x4 operator |(Int32x4 other)
```

The bit-wise or operator.
