---
title: RelativeRectTween
slug: RelativeRectTween-class
---

An interpolation between two relative rects.

This class specializes the interpolation of [Tween<RelativeRect>] to use [RelativeRect.lerp].

See [Tween] for a discussion on how to use interpolation objects.

## 构造函数

### new

```dart
RelativeRectTween({T? begin, T? end})
```

Creates a [RelativeRect] tween.

The [begin] and [end] properties may be null; the null value is treated as [RelativeRect.fill].

## 实例方法

### lerp

```dart
RelativeRect lerp(double t)
```

override
Returns the value this variable has at the given animation clock value.

