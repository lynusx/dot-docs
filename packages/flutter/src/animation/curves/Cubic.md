---
title: Cubic
slug: Cubic-class
---

单位区间的三次多项式映射。

[Curves] 类中包含一些常用的三次曲线：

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

[Cubic] 类实现的是三阶贝塞尔曲线。

另请参阅：

- [Curves]，其中提供了更多预定义曲线。
- [CatmullRomCurve]，一条经过特定值的曲线。

## 构造函数

### new

```dart
const Cubic(double a, double b, double c, double d)
```

创建一条三次曲线。

比起创建新实例，更推荐使用 [Curves] 中已提供的常见三次曲线。

## 实例属性

### a

第一个控制点的 x 坐标。

经过点 (0, 0) 和第一个控制点的直线，在点 (0, 0) 处与曲线相切。

### b

第一个控制点的 y 坐标。

经过点 (0, 0) 和第一个控制点的直线，在点 (0, 0) 处与曲线相切。

### c

第二个控制点的 x 坐标。

经过点 (1, 1) 和第二个控制点的直线，在点 (1, 1) 处与曲线相切。

### d

第二个控制点的 y 坐标。

经过点 (1, 1) 和第二个控制点的直线，在点 (1, 1) 处与曲线相切。
