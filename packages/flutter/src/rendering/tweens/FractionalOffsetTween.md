---
title: FractionalOffsetTween
slug: FractionalOffsetTween-class
---

An interpolation between two fractional offsets.

This class specializes the interpolation of [Tween<FractionalOffset>] to be appropriate for fractional offsets.

See [Tween] for a discussion on how to use interpolation objects.

See also:

- [AlignmentTween], which interpolates between to [Alignment] objects.

## 构造函数

### new

```dart
FractionalOffsetTween({T? begin, T? end})
```

Creates a fractional offset tween.

The [begin] and [end] properties may be null; the null value is treated as meaning the center.

## 实例方法

### lerp

```dart
FractionalOffset? lerp(double t)
```

override
Returns the value this variable has at the given animation clock value.

