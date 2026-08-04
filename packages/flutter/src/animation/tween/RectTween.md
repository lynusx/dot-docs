---
title: RectTween
slug: RectTween-class
---

An interpolation between two rectangles.

This class specializes the interpolation of [Tween<Rect>] to use [Rect.lerp].

The values can be null, representing a zero-sized rectangle at the origin ([Rect.zero]).

See [Tween] for a discussion on how to use interpolation objects.

## 构造函数

### new

```dart
RectTween({T? begin, T? end})
```

Creates a [Rect] tween.

The [begin] and [end] properties may be null; the null value is treated as an empty rect at the top left corner.

## 实例方法

### lerp

```dart
Rect? lerp(double t)
```

override
Returns the value this variable has at the given animation clock value.

