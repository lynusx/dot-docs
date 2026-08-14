---
title: FlippedCurve
slug: FlippedCurve-class
---

一条曲线，是给定曲线经反转后再取反的结果。

此曲线以反向方式对给定曲线求值（即随着 t 从 0.0 增加到 1.0，曲线值从 1.0 变化到 0.0），并返回给定曲线取值的相反数（即 1.0 减去给定曲线的值）。

用于实现曲线上 [flipped] 获取器的正是这个类。

这在 [CurvedAnimation.reverseCurve] 中经常会用到。

{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_bounce_in.mp4}
{@animation 464 192 https://flutter.github.io/assets-for-api-docs/assets/animation/curve_flipped.mp4}

另请参阅：

- [Curve.flipped]，用于获取某个 [Curve] 对应的 [FlippedCurve]。
- [ReverseAnimation]，反转的是 [Animation] 而非 [Curve]。
- [CurvedAnimation]，可分别指定正向曲线和反向曲线。

## 构造函数

### new

```dart
const FlippedCurve(Curve curve)
```

创建一条翻转曲线。

## 实例属性

### curve
被翻转的曲线。

