---
title: BallisticScrollActivity
slug: BallisticScrollActivity-class
---

The activity a scroll view performs after being set into motion.

For example, a [BallisticScrollActivity] is used when the user lifts their finger off the screen after a [DragScrollActivity], to continue the scrolling motion starting from the current velocity.

[BallisticScrollActivity] is also used to restore a scroll view to a valid scroll offset when the geometry of the scroll view changes. In these situations, the [Simulation] typically starts with a zero velocity.

The scrolling will be driven by the given [Simulation]. If a [BallisticScrollActivity] is in progress when the scroll metrics change, then the activity will be replaced with a new ballistic activity starting from the current velocity (see [ScrollPhysics.createBallisticSimulation]). To ensure the user perceives smooth motion across such a change, the simulation should typically be the result of [ScrollPhysics.createBallisticSimulation] for the scroll physics of the scroll view.

See also:

- [DrivenScrollActivity], which drives a scroll view through a given animation, without resetting to a ballistic simulation when scroll metrics change.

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

Creates an activity that sets into motion a scroll view.

The simulation should typically be the result of [ScrollPhysics.createBallisticSimulation] for the scroll physics of the scroll view.

## 实例方法

### applyMoveTo

```dart
bool applyMoveTo(double value)
```

Move the position to the given location.

If the new position was fully applied, returns true. If there was any overflow, returns false.

The default implementation calls [ScrollActivityDelegate.setPixels] and returns true if the overflow was zero.

