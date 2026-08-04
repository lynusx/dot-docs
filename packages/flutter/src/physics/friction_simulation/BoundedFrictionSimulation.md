---
title: BoundedFrictionSimulation
slug: BoundedFrictionSimulation-class
---

A [FrictionSimulation] that clamps the modeled particle to a specific range of values.

Only the position is clamped. The velocity [dx] will continue to report unbounded simulated velocities once the particle has reached the bounds.

## 构造函数

### new

```dart
BoundedFrictionSimulation(
  double drag,
  double position,
  double velocity,
  double _minX,
  double _maxX,
)
```

Creates a [BoundedFrictionSimulation] with the given arguments, namely: the fluid drag coefficient _cₓ_, a unitless value; the initial position _x₀_, in the same length units as used for [x]; the initial velocity _dx₀_, in the same velocity units as used for [dx], the minimum value for the position, and the maximum value for the position. The minimum and maximum values must be in the same units as the initial position, and the initial position must be within the given range.

