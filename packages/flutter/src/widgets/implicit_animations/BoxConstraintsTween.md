---
title: BoxConstraintsTween
slug: BoxConstraintsTween-class
---

An interpolation between two [BoxConstraints].

This class specializes the interpolation of [Tween<BoxConstraints>] to use [BoxConstraints.lerp].

See [Tween] for a discussion on how to use interpolation objects.

## 构造函数

### new

```dart
BoxConstraintsTween({T? begin, T? end})
```

Creates a [BoxConstraints] tween.

The [begin] and [end] properties may be null; the null value is treated as a tight constraint of zero size.

## 实例方法

### lerp

```dart
BoxConstraints lerp(double t)
```

override
Returns the value this variable has at the given animation clock value.

