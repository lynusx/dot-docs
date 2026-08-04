---
title: Cubic
slug: Cubic-class
---

A cubic polynomial mapping of the unit interval.

The [Curves] class contains some commonly used cubic curves:

- [Curves.fastLinearToSlowEaseIn]
- [Curves.ease]
- [Curves.easeIn]
- [Curves.easeInToLinear]
- [Curves.easeInSine]
- [Curves.easeInQuad]
- [Curves.easeInCubic]
- [Curves.easeInQuart]
- [Curves.easeInQuint]
- [Curves.easeInExpo]
- [Curves.easeInCirc]
- [Curves.easeInBack]
- [Curves.easeOut]
- [Curves.linearToEaseOut]
- [Curves.easeOutSine]
- [Curves.easeOutQuad]
- [Curves.easeOutCubic]
- [Curves.easeOutQuart]
- [Curves.easeOutQuint]
- [Curves.easeOutExpo]
- [Curves.easeOutCirc]
- [Curves.easeOutBack]
- [Curves.easeInOut]
- [Curves.easeInOutSine]
- [Curves.easeInOutQuad]
- [Curves.easeInOutCubic]
- [Curves.easeInOutQuart]
- [Curves.easeInOutQuint]
- [Curves.easeInOutExpo]
- [Curves.easeInOutCirc]
- [Curves.easeInOutBack]
- [Curves.fastOutSlowIn]
- [Curves.slowMiddle]

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_fast_linear_to_slow_ease_in.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_to_linear.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_sine.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_quad.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_cubic.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_quart.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_quint.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_expo.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_circ.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_back.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_linear_to_ease_out.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_sine.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_quad.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_cubic.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_quart.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_quint.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_expo.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_circ.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_out_back.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_sine.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_quad.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_cubic.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_quart.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_quint.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_expo.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_circ.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_ease_in_out_back.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_fast_out_slow_in.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_slow_middle.mp4}

The [Cubic] class implements third-order Bézier curves.

See also:

- [Curves], where many more predefined curves are available.
- [CatmullRomCurve], a curve which passes through specific values.

## 构造函数

### new

```dart
const Cubic(double a, double b, double c, double d)
```

Creates a cubic curve.

Rather than creating a new instance, consider using one of the common cubic curves in [Curves].

## 实例属性

### a
The x coordinate of the first control point.

The line through the point (0, 0) and the first control point is tangent to the curve at the point (0, 0).

### b
The y coordinate of the first control point.

The line through the point (0, 0) and the first control point is tangent to the curve at the point (0, 0).

### c
The x coordinate of the second control point.

The line through the point (1, 1) and the second control point is tangent to the curve at the point (1, 1).

### d
The y coordinate of the second control point.

The line through the point (1, 1) and the second control point is tangent to the curve at the point (1, 1).

