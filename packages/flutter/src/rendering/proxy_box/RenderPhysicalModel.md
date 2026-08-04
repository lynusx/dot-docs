---
title: RenderPhysicalModel
slug: RenderPhysicalModel-class
---

Creates a physical model layer that clips its child to a rounded rectangle.

A physical model layer casts a shadow based on its [elevation].

## 构造函数

### new

```dart
RenderPhysicalModel({
  RenderBox? child,
  BoxShape shape = BoxShape.rectangle,
  Clip clipBehavior,
  BorderRadius? borderRadius,
  double elevation = 0.0,
  required Color color,
  Color shadowColor = const Color(0xFF000000),
})
```

Creates a rounded-rectangular clip.

The [color] is required.

The [elevation] parameter must be non-negative.

## 实例属性

### borderRadius
no setter
The border radius of the rounded corners.

Values are clamped so that horizontal and vertical radii sums do not exceed width/height.

This property is ignored if the [shape] is not [BoxShape.rectangle].

The value null is treated like [BorderRadius.zero].

### shape
no setter
The shape of the layer.

Defaults to [BoxShape.rectangle]. The [borderRadius] affects the corners of the rectangle.

