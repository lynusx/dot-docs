---
title: BallisticScrollActivity
slug: BallisticScrollActivity-class
---

滚动视图在被赋予运动之后所处于的活动状态。

例如，在 [DragScrollActivity] 之后，当用户手指离开屏幕时，会使用 [BallisticScrollActivity] 从当前速度开始继续滚动运动。

当滚动视图的几何结构发生变化时，[BallisticScrollActivity] 还用于将滚动视图恢复到有效的滚动偏移量。在这类场景中，[Simulation] 通常以零速度开始。

滚动将由给定的 [Simulation] 驱动。如果滚动度量（scroll metrics）发生变化时正有一个 [BallisticScrollActivity] 在进行中，该活动将被替换为一个从当前速度开始的新弹道活动（见 [ScrollPhysics.createBallisticSimulation]）。为了让用户在这类变化中感受到平滑的运动，该 simulation 通常应该是针对该滚动视图的滚动物理特性调用 [ScrollPhysics.createBallisticSimulation] 所得到的结果。

另请参阅：

- [DrivenScrollActivity]：通过给定动画驱动滚动视图，滚动度量变化时不会重置为弹道模拟。

## 构造函数

### new

```dart
BallisticScrollActivity(
  super.delegate,
  Simulation simulation,
  TickerProvider vsync,
  bool shouldIgnorePointer,
)
```

创建一个使滚动视图开始运动的活动。

该 simulation 通常应该是针对该滚动视图的滚动物理特性调用 [ScrollPhysics.createBallisticSimulation] 所得到的结果。

## 实例方法

### applyMoveTo

```dart
bool applyMoveTo(double value)
```

将位置移动到给定位置。

如果新位置被完全应用，返回 true；如果出现任何溢出，返回 false。

默认实现调用 [ScrollActivityDelegate.setPixels]，如果溢出量为零则返回 true。
