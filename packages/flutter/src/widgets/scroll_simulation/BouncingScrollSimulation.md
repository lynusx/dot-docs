---
title: BouncingScrollSimulation
slug: BouncingScrollSimulation-class
---

一种与 iOS 相匹配的滚动物理效果实现。

另请参阅：

- [ClampingScrollSimulation]，它实现了 Android 的滚动物理效果。

## 构造函数

### new

```dart
BouncingScrollSimulation({
  required double position,
  required double velocity,
  required double leadingExtent,
  required double trailingExtent,
  required SpringDescription spring,
  double constantDeceleration = 0,
  Tolerance tolerance,
})
```

使用给定参数为 iOS 上的滚动创建一个模拟组。

position 和 velocity 参数所使用的单位，必须分别与 [x] 和 [dx] 方法所期望的单位一致（通常分别为逻辑像素和逻辑像素每秒）。

leading 和 trailing 范围必须使用长度单位，与 position 参数所用单位以及 [x] 方法所期望的单位相同（通常为逻辑像素）。

提供的 [SpringDescription] 所使用的单位也必须与其他参数保持一致。如果省略 `spring` 描述，则会使用一组默认常量；这些默认值假设长度单位为逻辑像素。

## 静态属性

### maxSpringTransferVelocity

可以从弹道滚动的惯性转移到过度滚动（overscroll）中的最大速度。

## 实例属性

### leadingExtent

当 [x] 低于此值时，该模拟会从内部摩擦模型切换到弹簧模型，使 [x] "弹回" [leadingExtent]。

### spring

用于将 [x] 带回 [leadingExtent] 或 [trailingExtent] 的弹簧。

### trailingExtent

当 [x] 超过此值时，该模拟会从内部摩擦模型切换到弹簧模型，使 [x] "弹回" [trailingExtent]。
