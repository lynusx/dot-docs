---
title: RenderSliverPadding
slug: RenderSliverPadding-class
---

Insets a [RenderSliver], applying padding on each side.

A [RenderSliverPadding] object wraps the [SliverGeometry.layoutExtent] of its child. Any incoming [SliverConstraints.overlap] is ignored and not passed on to the child.

{@macro flutter.rendering.RenderSliverEdgeInsetsPadding}

## 构造函数

### new

```dart
RenderSliverPadding({
  required EdgeInsetsGeometry padding,
  TextDirection? textDirection,
  RenderSliver? child,
})
```

Creates a render object that insets its child in a viewport.

The [padding] argument must have non-negative insets.

## 实例属性

### padding
no setter
The amount to pad the child in each dimension.

If this is set to an [EdgeInsetsDirectional] object, then [textDirection] must not be null.

### textDirection
no setter
The text direction with which to resolve [padding].

This may be changed to null, but only after the [padding] has been changed to a value that does not depend on the direction.

