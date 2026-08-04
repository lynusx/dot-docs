---
title: ClipRRect
slug: ClipRRect-class
---

A widget that clips its child using a rounded rectangle.

By default, [ClipRRect] uses its own bounds as the base rectangle for the clip, but the size and location of the clip can be customized using a custom [clipper].

{@youtube 560 315 https://www.youtube.com/watch?v=eI43jkQkrvs}

{@tool dartpad}
This example shows various [ClipRRect]s applied to containers.

** See code in examples/api/lib/widgets/basic/clip_rrect.0.dart **
{@end-tool}

## Troubleshooting

### Why doesn't my [ClipRRect] child have rounded corners?

When a [ClipRRect] is bigger than the child it contains, its rounded corners could be drawn in unexpected positions. Make sure that [ClipRRect] and its child have the same bounds (by shrinking the [ClipRRect] with a [FittedBox] or by growing the child).

{@tool dartpad}
This example shows a [ClipRRect] that adds round corners to an image.

** See code in examples/api/lib/widgets/basic/clip_rrect.1.dart **
{@end-tool}

See also:

- [CustomClipper], for information about creating custom clips.
- [ClipRect], for more efficient clips without rounded corners.
- [ClipRSuperellipse], for a similar clipping shape with smoother transitions between the straight sides and the rounded corners. This shape closely matches the rounded rectangles commonly used in Apple’s design language, resembling the `RoundedRectangle` shape in SwiftUI with the `.continuous` corner style.
- [ClipOval], for an elliptical clip.
- [ClipPath], for an arbitrarily shaped clip.

## 构造函数

### new

```dart
const ClipRRect({
  Key? key,
  BorderRadiusGeometry borderRadius = BorderRadius.zero,
  CustomClipper<RRect>? clipper,
  Clip clipBehavior = Clip.antiAlias,
  Widget? child,
})
```

Creates a rounded-rectangular clip.

The [borderRadius] defaults to [BorderRadius.zero], i.e. a rectangle with right-angled corners.

If [clipper] is non-null, then [borderRadius] is ignored.

If [clipBehavior] is [Clip.none], no clipping will be applied.

## 实例属性

### borderRadius
The border radius of the rounded corners.

Values are clamped so that horizontal and vertical radii sums do not exceed width/height.

This value is ignored if [clipper] is non-null.

### clipBehavior
{@macro flutter.rendering.ClipRectLayer.clipBehavior}

Defaults to [Clip.antiAlias].

### clipper
If non-null, determines which clip to use.

