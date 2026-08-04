---
title: BouncingScrollSimulation
slug: BouncingScrollSimulation-class
---

An implementation of scroll physics that matches iOS.

See also:

- [ClampingScrollSimulation], which implements Android scroll physics.

## 构造函数

### new

```dart
BouncingScrollSimulation({
  required double position,
  required double velocity,
  required double leadingExtent,
  required double trailingExtent,
  required SpringDescription spring,
  double constantDeceleration = 0,
  Tolerance tolerance,
})
```

Creates a simulation group for scrolling on iOS, with the given parameters.

The position and velocity arguments must use the same units as will be expected from the [x] and [dx] methods respectively (typically logical pixels and logical pixels per second respectively).

The leading and trailing extents must use the unit of length, the same unit as used for the position argument and as expected from the [x] method (typically logical pixels).

The units used with the provided [SpringDescription] must similarly be consistent with the other arguments. A default set of constants is used for the `spring` description if it is omitted; these defaults assume that the unit of length is the logical pixel.

## 静态属性

### maxSpringTransferVelocity
The maximum velocity that can be transferred from the inertia of a ballistic scroll into overscroll.

## 实例属性

### leadingExtent
When [x] falls below this value the simulation switches from an internal friction model to a spring model which causes [x] to "spring" back to [leadingExtent].

### spring
The spring used to return [x] to either [leadingExtent] or [trailingExtent].

### trailingExtent
When [x] exceeds this value the simulation switches from an internal friction model to a spring model which causes [x] to "spring" back to [trailingExtent].

