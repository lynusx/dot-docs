---
title: EdgeInsetsGeometryTween
slug: EdgeInsetsGeometryTween-class
---

An interpolation between two [EdgeInsetsGeometry]s.

This class specializes the interpolation of [Tween<EdgeInsetsGeometry>] to use [EdgeInsetsGeometry.lerp].

See [Tween] for a discussion on how to use interpolation objects.

See also:

- [EdgeInsetsTween], which interpolates between two [EdgeInsets] objects.

## 构造函数

### new

```dart
EdgeInsetsGeometryTween({T? begin, T? end})
```

Creates an [EdgeInsetsGeometry] tween.

The [begin] and [end] properties may be null; the null value is treated as an [EdgeInsetsGeometry] with no inset.

## 实例方法

### lerp

```dart
EdgeInsetsGeometry lerp(double t)
```

override
Returns the value this variable has at the given animation clock value.

