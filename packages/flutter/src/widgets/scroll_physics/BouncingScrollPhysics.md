---
title: BouncingScrollPhysics
slug: BouncingScrollPhysics-class
---

Scroll physics for environments that allow the scroll offset to go beyond the bounds of the content, but then bounce the content back to the edge of those bounds.

This is the behavior typically seen on iOS.

[BouncingScrollPhysics] by itself will not create an overscroll effect if the contents of the scroll view do not extend beyond the size of the viewport. To create the overscroll and bounce effect regardless of the length of your scroll view, combine with [AlwaysScrollableScrollPhysics].

{@tool snippet}
```dart
const BouncingScrollPhysics(parent: AlwaysScrollableScrollPhysics())
```
{@end-tool}

See also:

- [ScrollConfiguration], which uses this to provide the default scroll behavior on iOS.
- [ClampingScrollPhysics], which is the analogous physics for Android's clamping behavior.
- [ScrollPhysics], for more examples of combining [ScrollPhysics] objects of different types to get the desired scroll physics.

## 构造函数

### new

```dart
const BouncingScrollPhysics({
  ScrollDecelerationRate decelerationRate = ScrollDecelerationRate.normal,
  ScrollPhysics? parent,
})
```

Creates scroll physics that bounce back from the edge.

## 实例属性

### decelerationRate
Used to determine parameters for friction simulations.

## 实例方法

### carriedMomentum

```dart
double carriedMomentum(double existingVelocity)
```

override
Momentum build-up function that mimics iOS's scroll speed increase with repeated flings.

The velocity of the last fling is not an important factor. Existing speed and (related) time since last fling are factors for the velocity transfer calculations.

### frictionFactor

```dart
double frictionFactor(double overscrollFraction)
```

The multiple applied to overscroll to make it appear that scrolling past the edge of the scrollable contents is harder than scrolling within bounds. This is done by reducing the ratio of the scroll effect output vs the scroll gesture input.

This factor starts at 0.52 for [ScrollDecelerationRate.normal] and 0.26 for [ScrollDecelerationRate.fast].

The `overscrollFraction` represents how far past the edge the user has dragged, where 0.0 means no overscroll. As this value increases, the friction factor decreases quadratically, making further overscroll harder.

