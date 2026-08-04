---
title: ClampingScrollSimulation
slug: ClampingScrollSimulation-class
---

An implementation of scroll physics that aligns with Android.

For any value of [velocity], this travels the same total distance as the Android scroll physics.

This scroll physics has been adjusted relative to Android's in order to make it ballistic, meaning that the deceleration at any moment is a function only of the current velocity [dx] and does not depend on how long ago the simulation was started.  (This is required by Flutter's scrolling protocol, where [ScrollActivityDelegate.goBallistic] may restart a scroll activity using only its current velocity and the scroll position's own state.) Compared to this scroll physics, Android's moves faster at the very beginning, then slower, and it ends at the same place but a little later.

Times are measured in seconds, and positions in logical pixels.

See also:

- [BouncingScrollSimulation], which implements iOS scroll physics.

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

Creates a scroll physics simulation that aligns with Android scrolling.

## 实例属性

### friction
The amount of friction the particle experiences as it travels.

The more friction the particle experiences, the sooner it stops and the less far it travels.

The default value causes the particle to travel the same total distance as in the Android scroll physics.

### position
The position of the particle at the beginning of the simulation, in logical pixels.

### velocity
The velocity at which the particle is traveling at the beginning of the simulation, in logical pixels per second.

