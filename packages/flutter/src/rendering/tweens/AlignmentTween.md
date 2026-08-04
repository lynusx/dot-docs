---
title: AlignmentTween
slug: AlignmentTween-class
---

An interpolation between two alignments.

This class specializes the interpolation of [Tween<Alignment>] to be appropriate for alignments.

See [Tween] for a discussion on how to use interpolation objects.

See also:

- [AlignmentGeometryTween], which interpolates between two [AlignmentGeometry] objects.

## 构造函数

### new

```dart
AlignmentTween({T? begin, T? end})
```

Creates a fractional offset tween.

The [begin] and [end] properties may be null; the null value is treated as meaning the center.

## 实例方法

### lerp

```dart
Alignment lerp(double t)
```

override
Returns the value this variable has at the given animation clock value.

