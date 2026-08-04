---
title: Curve
slug: Curve-class
---

An parametric animation easing curve, i.e. a mapping of the unit interval to the unit interval.

Easing curves are used to adjust the rate of change of an animation over time, allowing them to speed up and slow down, rather than moving at a constant rate.

A [Curve] must map t=0.0 to 0.0 and t=1.0 to 1.0.

See also:

- [Curves], a collection of common animation easing curves.
- [CurveTween], which can be used to apply a [Curve] to an [Animation].
- [Canvas.drawArc], which draws an arc, and has nothing to do with easing curves.
- [Animatable], for a more flexible interface that maps fractions to arbitrary values.

## 构造函数

### new

```dart
const Curve()
```

Abstract const constructor to enable subclasses to provide const constructors so that they can be used in const expressions.

## 实例属性

### flipped
no setter
Returns a new curve that is the reversed inversion of this one.

This is often useful with [CurvedAnimation.reverseCurve].

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_bounce_in.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_flipped.mp4}

See also:

- [FlippedCurve], the class that is used to implement this getter.
- [ReverseAnimation], which reverses an [Animation] rather than a [Curve].
- [CurvedAnimation], which can take a separate curve and reverse curve.

## 实例方法

### transform

```dart
double transform(double t)
```

override
Returns the value of the curve at point `t`.

This function must ensure the following:
- The value of `t` must be between 0.0 and 1.0
- Values of `t`=0.0 and `t`=1.0 must be mapped to 0.0 and 1.0, respectively.

It is recommended that subclasses override [transformInternal] instead of this function, as the above cases are already handled in the default implementation of [transform], which delegates the remaining logic to [transformInternal].

