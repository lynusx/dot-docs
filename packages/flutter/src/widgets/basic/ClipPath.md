---
title: ClipPath
slug: ClipPath-class
---

A widget that clips its child using a path.

Calls a callback on a delegate whenever the widget is to be painted. The callback returns a path and the widget prevents the child from painting outside the path.

{@youtube 560 315 https://www.youtube.com/watch?v=oAUebVIb-7s}

Clipping to a path is expensive. Certain shapes have more optimized widgets:

- To clip to a rectangle, consider [ClipRect].
- To clip to an oval or circle, consider [ClipOval].
- To clip to a rounded rectangle, consider [ClipRRect].

To clip to a particular [ShapeBorder], consider using either the [ClipPath.shape] static method or the [ShapeBorderClipper] custom clipper class.

## 构造函数

### new

```dart
const ClipPath({
  Key? key,
  CustomClipper<Path>? clipper,
  Clip clipBehavior = Clip.antiAlias,
  Widget? child,
})
```

Creates a path clip.

If [clipper] is null, the clip will be a rectangle that matches the layout size and location of the child. However, rather than use this default, consider using a [ClipRect], which can achieve the same effect more efficiently.

If [clipBehavior] is [Clip.none], no clipping will be applied.

## 静态方法

### shape

```dart
Widget shape({
  Key? key,
  required ShapeBorder shape,
  Clip clipBehavior = Clip.antiAlias,
  Widget? child,
})
```

Creates a shape clip.

Uses a [ShapeBorderClipper] to configure the [ClipPath] to clip to the given [ShapeBorder].

## 实例属性

### clipBehavior
{@macro flutter.rendering.ClipRectLayer.clipBehavior}

Defaults to [Clip.antiAlias].

### clipper
If non-null, determines which clip to use.

The default clip, which is used if this property is null, is the bounding box rectangle of the widget. [ClipRect] is a more efficient way of obtaining that effect.

