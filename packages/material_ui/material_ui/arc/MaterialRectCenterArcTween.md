---
title: MaterialRectCenterArcTween
slug: MaterialRectCenterArcTween-class
---

A [Tween] that interpolates a [Rect] by moving it along a circular arc from [begin]'s [Rect.center] to [end]'s [Rect.center] while interpolating the rectangle's width and height.

The arc that defines that center of the interpolated rectangle as it morphs from [begin] to [end] is a [MaterialPointArcTween].

See also:

- [MaterialRectArcTween], A [Tween] that interpolates a [Rect] by having its opposite corners follow circular arcs.
- [Tween], for a discussion on how to use interpolation objects.
- [MaterialPointArcTween], the analog for [Offset] interpolation.
- [RectTween], which does a linear rectangle interpolation.
- [Hero.createRectTween], which can be used to specify the tween that defines a hero's path.

## 构造函数

### new

```dart
MaterialRectCenterArcTween({super.begin, super.end})
```

Creates a [Tween] for animating [Rect]s along a circular arc.

The [begin] and [end] properties must be non-null before the tween is first used, but the arguments can be null if the values are going to be filled in later.

## 实例属性

### centerArc

no setter
If [begin] and [end] are non-null, returns a tween that interpolates along a circular arc between [begin]'s [Rect.center] and [end]'s [Rect.center].
