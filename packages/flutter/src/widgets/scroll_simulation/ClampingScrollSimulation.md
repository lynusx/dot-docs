---
title: ClampingScrollSimulation
slug: ClampingScrollSimulation-class
---

一种与 Android 保持一致的滚动物理效果实现。

对于任意 [velocity] 值，此效果所滚动的总距离与 Android 的滚动物理效果相同。

相较于 Android 的实现，此滚动物理效果经过了调整，以使其具备弹道特性（ballistic），也就是说，任意时刻的减速度都只是当前速度 [dx] 的函数，而不依赖于模拟开始已经过去了多长时间（Flutter 的滚动协议要求如此，因为 [ScrollActivityDelegate.goBallistic] 可能只依据当前速度和滚动位置自身的状态来重新启动一次滚动活动）。与此滚动物理效果相比，Android 的实现在开始时移动得更快，随后变慢，最终停在相同的位置，但略晚一些。

时间以秒为单位度量，位置以逻辑像素为单位。

另请参阅：

- [BouncingScrollSimulation]，它实现了 iOS 的滚动物理效果。

## 构造函数

### new

```dart
ClampingScrollSimulation({
  required double position,
  required double velocity,
  double friction = 0.015,
  Tolerance tolerance,
})
```

创建一个与 Android 滚动保持一致的滚动物理效果模拟。

## 实例属性

### friction

粒子在移动过程中所受到的摩擦力大小。

粒子受到的摩擦力越大，它停下来得就越早，移动的距离也就越短。

默认值使粒子移动的总距离与 Android 滚动物理效果中的相同。

### position

模拟开始时粒子所处的位置，单位为逻辑像素。

### velocity

模拟开始时粒子的移动速度，单位为逻辑像素每秒。
