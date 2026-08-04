---
title: ClipRect
slug: ClipRect-class
---

A widget that clips its child using a rectangle.

By default, [ClipRect] prevents its child from painting outside its bounds, but the size and location of the clip rect can be customized using a custom [clipper].

[ClipRect] is commonly used with these widgets, which commonly paint outside their bounds:

- [CustomPaint]
- [CustomSingleChildLayout]
- [CustomMultiChildLayout]
- [Align] and [Center] (e.g., if [Align.widthFactor] or [Align.heightFactor] is less than 1.0).
- [OverflowBox]
- [SizedOverflowBox]

{@tool snippet}

For example, by combining a [ClipRect] with an [Align], one can show just the top half of an [Image]:

```dart
ClipRect(
  child: Align(
    alignment: Alignment.topCenter,
    heightFactor: 0.5,
    child: Image.network(userAvatarUrl),
  ),
)
```
{@end-tool}

See also:

- [CustomClipper], for information about creating custom clips.
- [ClipRRect], for a clip with rounded corners.
- [ClipOval], for an elliptical clip.
- [ClipPath], for an arbitrarily shaped clip.

## 构造函数

### new

```dart
const ClipRect({
  Key? key,
  CustomClipper<Rect>? clipper,
  Clip clipBehavior = Clip.hardEdge,
  Widget? child,
})
```

Creates a rectangular clip.

If [clipper] is null, the clip will match the layout size and position of the child.

If [clipBehavior] is [Clip.none], no clipping will be applied.

## 实例属性

### clipBehavior
{@macro flutter.rendering.ClipRectLayer.clipBehavior}

Defaults to [Clip.hardEdge].

### clipper
If non-null, determines which clip to use.

