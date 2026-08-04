---
title: PhysicalModel
slug: PhysicalModel-class
---

A widget representing a physical layer that clips its children to a shape.

{@youtube 560 315 https://www.youtube.com/watch?v=XgUOSS30OQk}

Physical layers cast shadows based on an [elevation] which is nominally in logical pixels, coming vertically out of the rendering surface.

For shapes that cannot be expressed as a rectangle with rounded corners use [PhysicalShape].

See also:

- [AnimatedPhysicalModel], which animates property changes smoothly over a given duration.
- [DecoratedBox], which can apply more arbitrary shadow effects.
- [ClipRect], which applies a clip to its child.

## 构造函数

### new

```dart
const PhysicalModel({
  Key? key,
  BoxShape shape = BoxShape.rectangle,
  Clip clipBehavior = Clip.none,
  BorderRadius? borderRadius,
  double elevation = 0.0,
  required Color color,
  Color shadowColor = const Color(0xFF000000),
  Widget? child,
})
```

Creates a physical model with a rounded-rectangular clip.

The [color] is required; physical things have a color.

The [shape], [elevation], [color], [clipBehavior], and [shadowColor] must not be null. Additionally, the [elevation] must be non-negative.

## 实例属性

### borderRadius
The border radius of the rounded corners.

Values are clamped so that horizontal and vertical radii sums do not exceed width/height.

This is ignored if the [shape] is not [BoxShape.rectangle].

### clipBehavior
{@macro flutter.material.Material.clipBehavior}

Defaults to [Clip.none].

### color
The background color.

### elevation
The z-coordinate relative to the parent at which to place this physical object.

The value is non-negative.

### shadowColor
The shadow color.

### shape
The type of shape.

