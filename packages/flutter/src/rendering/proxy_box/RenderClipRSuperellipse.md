---
title: RenderClipRSuperellipse
slug: RenderClipRSuperellipse-class
---

Clips its child using a rounded superellipse.

By default, [RenderClipRSuperellipse] uses its own bounds as the base rectangle for the clip, but the size and location of the clip can be customized using a custom [clipper].

Hit tests are performed based on the bounding box of the RSuperellipse.

## 构造函数

### new

```dart
RenderClipRSuperellipse({
  RenderBox? child,
  BorderRadiusGeometry borderRadius = BorderRadius.zero,
  CustomClipper<T>? clipper,
  Clip clipBehavior,
  TextDirection? textDirection,
})
```

Creates a rounded-superellipse clip.

The [borderRadius] defaults to [BorderRadius.zero], i.e. a rectangle with right-angled corners.

If [clipBehavior] is [Clip.none], no clipping will be applied.

## 实例属性

### borderRadius
no setter
The border radius of the rounded corners.

Values are clamped so that horizontal and vertical radii sums do not exceed width/height.

This value is ignored if [clipper] is non-null.

### textDirection
no setter
The text direction with which to resolve [borderRadius].

