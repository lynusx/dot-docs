---
title: MaterialPointArcTween
slug: MaterialPointArcTween-class
---

A [Tween] that interpolates an [Offset] along a circular arc.

This class specializes the interpolation of [Tween<Offset>] so that instead of a straight line, the intermediate points follow the arc of a circle in a manner consistent with Material Design principles.

The arc's radius is related to the bounding box that contains the [begin] and [end] points. If the bounding box is taller than it is wide, then the center of the circle will be horizontally aligned with the end point. Otherwise the center of the circle will be aligned with the begin point. The arc's sweep is always less than or equal to 90 degrees.

See also:

- [Tween], for a discussion on how to use interpolation objects.
- [MaterialRectArcTween], which extends this concept to interpolating [Rect]s.

## 构造函数

### new

```dart
MaterialPointArcTween({super.begin, super.end})
```

Creates a [Tween] for animating [Offset]s along a circular arc.

The [begin] and [end] properties must be non-null before the tween is first used, but the arguments can be null if the values are going to be filled in later.

## 实例属性

### beginAngle

no setter
The beginning of the arc's sweep in radians, measured from the positive x axis. Positive angles turn clockwise.

This will be null if [begin] and [end] are horizontally or vertically aligned, or if either is null.

### center

no setter
The center of the circular arc, null if [begin] and [end] are horizontally or vertically aligned, or if either is null.

### endAngle

no setter
The end of the arc's sweep in radians, measured from the positive x axis. Positive angles turn clockwise.

This will be null if [begin] and [end] are horizontally or vertically aligned, or if either is null.

### radius

no setter
The radius of the circular arc, null if [begin] and [end] are horizontally or vertically aligned, or if either is null.
