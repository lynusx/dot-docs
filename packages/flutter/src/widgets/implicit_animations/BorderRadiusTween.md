---
title: BorderRadiusTween
slug: BorderRadiusTween-class
---

An interpolation between two [BorderRadius]s.

This class specializes the interpolation of [Tween<BorderRadius>] to use [BorderRadius.lerp].

See [Tween] for a discussion on how to use interpolation objects.

## 构造函数

### new

```dart
BorderRadiusTween({T? begin, T? end})
```

Creates a [BorderRadius] tween.

The [begin] and [end] properties may be null; the null value is treated as a right angle (no radius).

## 实例方法

### lerp

```dart
BorderRadius? lerp(double t)
```

override
Returns the value this variable has at the given animation clock value.

