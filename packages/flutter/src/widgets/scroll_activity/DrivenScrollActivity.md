---
title: DrivenScrollActivity
slug: DrivenScrollActivity-class
---

一个通过给定动画驱动滚动视图的活动。

例如，[DrivenScrollActivity] 用于实现 [ScrollController.animateTo]。

滚动将由给定的动画参数或给定的 [Simulation] 驱动。

与 [BallisticScrollActivity] 不同，如果滚动度量发生变化时正有一个 [DrivenScrollActivity] 在进行中，该活动会继续沿用其原本的动画。

另请参阅：

- [BallisticScrollActivity]：使滚动视图开始运动。

## 构造函数

### new

```dart
DrivenScrollActivity(
  super.delegate, {
  required double from,
  required double to,
  required Duration duration,
  required Curve curve,
  required TickerProvider vsync,
})
```

创建一个通过给定的动画参数驱动滚动视图的活动。

### simulation

```dart
DrivenScrollActivity.simulation(
  super.delegate,
  Simulation simulation, {
  required TickerProvider vsync,
})
```

创建一个通过给定的 [Simulation] 驱动滚动视图的活动。

## 实例属性

### done

无 setter
一个在该活动停止时完成的 [Future]。

例如，如果动画播放到结束，或用户以某种方式与滚动视图交互、导致动画在结束前停止，该 [Future] 都会完成。

## 实例方法

### applyMoveTo

```dart
bool applyMoveTo(double value)
```

将位置移动到给定位置。

如果新位置被完全应用，返回 true；如果出现任何溢出，返回 false。

默认实现调用 [ScrollActivityDelegate.setPixels]，如果溢出量为零则返回 true。
