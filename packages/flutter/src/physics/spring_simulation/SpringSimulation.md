---
title: SpringSimulation
slug: SpringSimulation-class
---

A spring simulation.

Models a particle attached to a spring that follows Hooke's law.

{@tool snippet}

This method triggers an [AnimationController] (a previously constructed `_controller` field) to simulate a spring oscillation.

```dart
void _startSpringMotion() {
  _controller.animateWith(SpringSimulation(
    const SpringDescription(
      mass: 1.0,
      stiffness: 300.0,
      damping: 15.0,
    ),
    0.0, // starting position
    1.0, // ending position
    0.0, // starting velocity
  ));
}
```
{@end-tool}

This [AnimationController] could be used with an [AnimatedBuilder] to animate the position of a child as if it were attached to a spring.

## 构造函数

### new

```dart
SpringSimulation(
  SpringDescription spring,
  double start,
  double end,
  double velocity, {
  bool snapToEnd = false,
  Tolerance tolerance,
})
```

Creates a spring simulation from the provided spring description, start distance, end distance, and initial velocity.

The units for the start and end distance arguments are arbitrary, but must be consistent with the units used for other lengths in the system.

The units for the velocity are L/T, where L is the aforementioned arbitrary unit of length, and T is the time unit used for driving the [SpringSimulation].

If `snapToEnd` is true, [x] will be set to `end` and [dx] to 0 when [isDone] returns true. This is useful for transitions that require the simulation to stop exactly at the end value, since the spring may not naturally reach the target precisely. Defaults to false.

## 实例属性

### type
no setter
The kind of spring being simulated, for debugging purposes.

This is derived from the [SpringDescription] provided to the [ SpringSimulation] constructor.

