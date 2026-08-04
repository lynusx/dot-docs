---
title: EdgeInsetsTween
slug: EdgeInsetsTween-class
---

An interpolation between two [EdgeInsets]s.

This class specializes the interpolation of [Tween<EdgeInsets>] to use [EdgeInsets.lerp].

See [Tween] for a discussion on how to use interpolation objects.

See also:

- [EdgeInsetsGeometryTween], which interpolates between two [EdgeInsetsGeometry] objects.

## 构造函数

### new

```dart
EdgeInsetsTween({T? begin, T? end})
```

Creates an [EdgeInsets] tween.

The [begin] and [end] properties may be null; the null value is treated as an [EdgeInsets] with no inset.

## 实例方法

### lerp

```dart
EdgeInsets lerp(double t)
```

override
Returns the value this variable has at the given animation clock value.

