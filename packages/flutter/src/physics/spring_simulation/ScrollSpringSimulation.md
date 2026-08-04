---
title: ScrollSpringSimulation
slug: ScrollSpringSimulation-class
---

A [SpringSimulation] where the value of [x] is guaranteed to have exactly the end value when the simulation [isDone].

## 构造函数

### new

```dart
ScrollSpringSimulation(
  SpringDescription spring,
  double start,
  double end,
  double velocity, {
  Tolerance tolerance,
})
```

Creates a spring simulation from the provided spring description, start distance, end distance, and initial velocity.

See the [SpringSimulation.new] constructor on the superclass for a discussion of the arguments' units.

