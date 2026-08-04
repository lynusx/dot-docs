---
title: ParametricCurve
slug: ParametricCurve-class
---

An abstract class providing an interface for evaluating a parametric curve.

A parametric curve transforms a parameter (hence the name) `t` along a curve to the value of the curve at that value of `t`. The curve can be of arbitrary dimension, but is typically a 1D, 2D, or 3D curve.

See also:

- [Curve], a 1D animation easing curve that starts at 0.0 and ends at 1.0.
- [Curve2D], a parametric curve that transforms the parameter to a 2D point.

## 构造函数

### new

```dart
const ParametricCurve()
```

Abstract const constructor to enable subclasses to provide const constructors so that they can be used in const expressions.

## 实例方法

### transform

```dart
T transform(double t)
```

Returns the value of the curve at point `t`.

This method asserts that t is between 0 and 1 before delegating to [transformInternal].

It is recommended that subclasses override [transformInternal] instead of this function, as the above case is already handled in the default implementation of [transform], which delegates the remaining logic to [transformInternal].

### transformInternal

```dart
T transformInternal(double t)
```

Returns the value of the curve at point `t`.

The given parametric value `t` will be between 0.0 and 1.0, inclusive.

