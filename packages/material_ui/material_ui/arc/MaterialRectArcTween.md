---
title: MaterialRectArcTween
slug: MaterialRectArcTween-class
---

A [Tween] that interpolates a [Rect] by having its opposite corners follow circular arcs.

This class specializes the interpolation of [Tween<Rect>] so that instead of growing or shrinking linearly, opposite corners of the rectangle follow arcs in a manner consistent with Material Design principles.

Specifically, the rectangle corners whose diagonals are closest to the overall direction of the animation follow arcs defined with [MaterialPointArcTween].

See also:

- [MaterialRectCenterArcTween], which interpolates a rect along a circular arc between the begin and end [Rect]'s centers.
- [Tween], for a discussion on how to use interpolation objects.
- [MaterialPointArcTween], the analog for [Offset] interpolation.
- [RectTween], which does a linear rectangle interpolation.
- [Hero.createRectTween], which can be used to specify the tween that defines a hero's path.

## 构造函数

### new

```dart
MaterialRectArcTween({super.begin, super.end})
```

Creates a [Tween] for animating [Rect]s along a circular arc.

The [begin] and [end] properties must be non-null before the tween is first used, but the arguments can be null if the values are going to be filled in later.

## 实例属性

### beginArc

no setter
The path of the corresponding [begin], [end] rectangle corners that lead the animation.

### endArc

no setter
The path of the corresponding [begin], [end] rectangle corners that trail the animation.
