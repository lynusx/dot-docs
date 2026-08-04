---
title: BorderTween
slug: BorderTween-class
---

An interpolation between two [Border]s.

This class specializes the interpolation of [Tween<Border>] to use [Border.lerp].

See [Tween] for a discussion on how to use interpolation objects.

## 构造函数

### new

```dart
BorderTween({T? begin, T? end})
```

Creates a [Border] tween.

The [begin] and [end] properties may be null; the null value is treated as having no border.

## 实例方法

### lerp

```dart
Border? lerp(double t)
```

override
Returns the value this variable has at the given animation clock value.

