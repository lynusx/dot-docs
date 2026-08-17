---
title: ReverseAnimation
slug: ReverseAnimation-class
---

作为另一个动画反向的动画。

如果父动画正从 0.0 正向运行到 1.0，则此动画会反向从 1.0 运行到 0.0。

使用 [ReverseAnimation] 与使用 `begin` 为 1.0、`end` 为 0.0 的 [Tween] 不同，因为补间动画不会改变动画的状态或方向。

另请参阅：

- [Curve.flipped] 和 [FlippedCurve]，它们在 [Curve] 上提供了类似的效果。
- [CurvedAnimation]，可以为动画的正向和反向分别指定不同的曲线。

## 构造函数

### new

```dart
ReverseAnimation(Animation<double> parent)
```

创建一个反向动画。

## 实例属性

### parent

此动画所反转的值和方向所属的动画。
