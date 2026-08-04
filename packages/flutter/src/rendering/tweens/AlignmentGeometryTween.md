---
title: AlignmentGeometryTween
slug: AlignmentGeometryTween-class
---

An interpolation between two [AlignmentGeometry].

This class specializes the interpolation of [Tween<AlignmentGeometry>] to be appropriate for alignments.

See [Tween] for a discussion on how to use interpolation objects.

See also:

- [AlignmentTween], which interpolates between two [Alignment] objects.

## 构造函数

### new

```dart
AlignmentGeometryTween({T? begin, T? end})
```

Creates a fractional offset geometry tween.

The [begin] and [end] properties may be null; the null value is treated as meaning the center.

## 实例方法

### lerp

```dart
AlignmentGeometry? lerp(double t)
```

override
Returns the value this variable has at the given animation clock value.

