---
title: DrivenScrollActivity
slug: DrivenScrollActivity-class
---

An activity that drives a scroll view through a given animation.

For example, a [DrivenScrollActivity] is used to implement [ScrollController.animateTo].

The scrolling will be driven by the given animation parameters or the given [Simulation].

Unlike a [BallisticScrollActivity], if a [DrivenScrollActivity] is in progress when the scroll metrics change, the activity will continue with its original animation.

See also:

- [BallisticScrollActivity], which sets into motion a scroll view.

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

Creates an activity that drives a scroll view through an animation given by animation parameters.

### simulation

```dart
DrivenScrollActivity.simulation(
  super.delegate,
  Simulation simulation, {
  required TickerProvider vsync,
})
```

Creates an activity that drives a scroll view through an animation given by a [Simulation].

## 实例属性

### done
no setter
A [Future] that completes when the activity stops.

For example, this [Future] will complete if the animation reaches the end or if the user interacts with the scroll view in way that causes the animation to stop before it reaches the end.

## 实例方法

### applyMoveTo

```dart
bool applyMoveTo(double value)
```

Move the position to the given location.

If the new position was fully applied, returns true. If there was any overflow, returns false.

The default implementation calls [ScrollActivityDelegate.setPixels] and returns true if the overflow was zero.

