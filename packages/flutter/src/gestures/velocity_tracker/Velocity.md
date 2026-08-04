---
title: Velocity
slug: Velocity-class
---

A velocity in two dimensions.

## 构造函数

### new

```dart
const Velocity({required Offset pixelsPerSecond})
```

Creates a [Velocity].

## 静态属性

### zero
A velocity that isn't moving at all.

## 实例属性

### pixelsPerSecond
The number of pixels per second of velocity in the x and y directions.

## 实例方法

### clampMagnitude

```dart
Velocity clampMagnitude(double minValue, double maxValue)
```

Return a velocity whose magnitude has been clamped to [minValue] and [maxValue].

If the magnitude of this Velocity is less than minValue then return a new Velocity with the same direction and with magnitude [minValue]. Similarly, if the magnitude of this Velocity is greater than maxValue then return a new Velocity with the same direction and magnitude [maxValue].

If the magnitude of this Velocity is within the specified bounds then just return this.

## 操作符

### +

```dart
Velocity operator +(Velocity other)
```

Return the sum of two velocities.

### -

```dart
Velocity operator -()
```

Return the negation of a velocity.

### -

```dart
Velocity operator -(Velocity other)
```

Return the difference of two velocities.

