---
title: FrictionSimulation
slug: FrictionSimulation-class
---

A simulation that applies a drag to slow a particle down.

Models a particle affected by fluid drag, e.g. air resistance.

The simulation ends when the velocity of the particle drops to zero (within the current velocity [tolerance]).

## 构造函数

### new

```dart
FrictionSimulation(
  double drag,
  double position,
  double velocity, {
  Tolerance tolerance,
  double constantDeceleration = 0,
})
```

Creates a [FrictionSimulation] with the given arguments, namely: the fluid drag coefficient _cₓ_, a unitless value; the initial position _x₀_, in the same length units as used for [x]; and the initial velocity _dx₀_, in the same velocity units as used for [dx].

### through

```dart
FrictionSimulation.through(
  double startPosition,
  double endPosition,
  double startVelocity,
  double endVelocity,
)
```

Creates a new friction simulation with its fluid drag coefficient (_cₓ_) set so as to ensure that the simulation starts and ends at the specified positions and velocities.

The positions must use the same units as expected from [x], and the velocities must use the same units as expected from [dx].

The sign of the start and end velocities must be the same, the magnitude of the start velocity must be greater than the magnitude of the end velocity, and the velocities must be in the direction appropriate for the particle to start from the start position and reach the end position.

## 实例属性

### finalX
no setter
The value of [x] at `double.infinity`.

## 实例方法

### timeAtX

```dart
double timeAtX(double x)
```

The time at which the value of `x(time)` will equal [x].

Returns `double.infinity` if the simulation will never reach [x].

