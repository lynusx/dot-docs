---
title: Split
slug: Split-class
---

A curve that progresses according to [beginCurve] until [split], then according to [endCurve].

Split curves are useful in situations where a widget must track the user's finger (which requires a linear animation), but can also be flung using a curve specified with the [endCurve] argument, after the finger is released. In such a case, the value of [split] would be the progress of the animation at the time when the finger was released.

For example, if [split] is set to 0.5, [beginCurve] is [Curves.linear], and [endCurve] is [Curves.easeOutCubic], then the bottom-left quarter of the curve will be a straight line, and the top-right quarter will contain the entire [Curves.easeOutCubic] curve.

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_split.mp4}

## 构造函数

### new

```dart
const Split(
  double split, {
  Curve beginCurve = Curves.linear,
  Curve endCurve = Curves.easeOutCubic,
})
```

Creates a split curve.

## 实例属性

### beginCurve
The curve to use before [split] is reached.

Defaults to [Curves.linear].

### endCurve
The curve to use after [split] is reached.

Defaults to [Curves.easeOutCubic].

### split
The progress value separating [beginCurve] from [endCurve].

The value before which the curve progresses according to [beginCurve] and after which the curve progresses according to [endCurve].

When t is exactly `split`, the curve has the value `split`.

Must be between 0 and 1.0, inclusively.

