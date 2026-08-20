---
title: ShapeBorderTween
slug: ShapeBorderTween-class
---

An interpolation between two [ShapeBorder]s.

This class specializes the interpolation of [Tween] to use [ShapeBorder.lerp].

## 构造函数

### new

```dart
ShapeBorderTween({super.begin, super.end})
```

Creates a [ShapeBorder] tween.

the [begin] and [end] properties may be null; see [ShapeBorder.lerp] for the null handling semantics.

## 实例方法

### lerp

```dart
ShapeBorder? lerp(double t)
```

override
Returns the value this tween has at the given animation clock value.
