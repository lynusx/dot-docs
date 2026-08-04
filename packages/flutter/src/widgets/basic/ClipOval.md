---
title: ClipOval
slug: ClipOval-class
---

A widget that clips its child using an oval.

{@youtube 560 315 https://www.youtube.com/watch?v=vzWWDO6whIM}

By default, inscribes an axis-aligned oval into its layout dimensions and prevents its child from painting outside that oval, but the size and location of the clip oval can be customized using a custom [clipper].

{@tool snippet}

This example clips an image of a cat using an oval.

```dart
ClipOval(
  child: Image.asset('images/cat.png'),
)
```
{@end-tool}

See also:

- [CustomClipper], for information about creating custom clips.
- [ClipRect], for more efficient clips without rounded corners.
- [ClipRRect], for a clip with rounded corners.
- [ClipPath], for an arbitrarily shaped clip.

## 构造函数

### new

```dart
const ClipOval({
  Key? key,
  CustomClipper<Rect>? clipper,
  Clip clipBehavior = Clip.antiAlias,
  Widget? child,
})
```

Creates an oval-shaped clip.

If [clipper] is null, the oval will be inscribed into the layout size and position of the child.

If [clipBehavior] is [Clip.none], no clipping will be applied.

## 实例属性

### clipBehavior
{@macro flutter.rendering.ClipRectLayer.clipBehavior}

Defaults to [Clip.antiAlias].

### clipper
If non-null, determines which clip to use.

The delegate returns a rectangle that describes the axis-aligned bounding box of the oval. The oval's axes will themselves also be axis-aligned.

If the [clipper] delegate is null, then the oval uses the widget's bounding box (the layout dimensions of the render object) instead.

