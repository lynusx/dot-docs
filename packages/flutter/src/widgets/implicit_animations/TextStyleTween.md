---
title: TextStyleTween
slug: TextStyleTween-class
---

An interpolation between two [TextStyle]s.

This class specializes the interpolation of [Tween<TextStyle>] to use [TextStyle.lerp].

This will not work well if the styles don't set the same fields.

See [Tween] for a discussion on how to use interpolation objects.

## 构造函数

### new

```dart
TextStyleTween({T? begin, T? end})
```

Creates a text style tween.

The [begin] and [end] properties must be non-null before the tween is first used, but the arguments can be null if the values are going to be filled in later.

## 实例方法

### lerp

```dart
TextStyle lerp(double t)
```

override
Returns the value this variable has at the given animation clock value.

