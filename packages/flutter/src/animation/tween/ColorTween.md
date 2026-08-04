---
title: ColorTween
slug: ColorTween-class
---

An interpolation between two colors.

This class specializes the interpolation of [Tween<Color>] to use [Color.lerp].

The values can be null, representing no color (which is distinct to transparent black, as represented by [Colors.transparent]).

See [Tween] for a discussion on how to use interpolation objects.

## 构造函数

### new

```dart
ColorTween({T? begin, T? end})
```

Creates a [Color] tween.

The [begin] and [end] properties may be null; the null value is treated as transparent.

We recommend that you do not pass [Colors.transparent] as [begin] or [end] if you want the effect of fading in or out of transparent. Instead prefer null. [Colors.transparent] refers to black transparent and thus will fade out of or into black which is likely unwanted.

## 实例方法

### lerp

```dart
Color? lerp(double t)
```

override
Returns the value this variable has at the given animation clock value.

