---
title: SizeTween
slug: SizeTween-class
---

An interpolation between two sizes.

This class specializes the interpolation of [Tween<Size>] to use [Size.lerp].

The values can be null, representing [Size.zero].

See [Tween] for a discussion on how to use interpolation objects.

## 构造函数

### new

```dart
SizeTween({T? begin, T? end})
```

Creates a [Size] tween.

The [begin] and [end] properties may be null; the null value is treated as an empty size.

## 实例方法

### lerp

```dart
Size? lerp(double t)
```

override
Returns the value this variable has at the given animation clock value.

