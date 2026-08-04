---
title: NestedScrollViewViewport
slug: NestedScrollViewViewport-class
---

The [Viewport] variant used by [NestedScrollView].

This viewport takes a [SliverOverlapAbsorberHandle] and notifies it any time the viewport needs to recompute its layout (e.g. when it is scrolled).

## 构造函数

### new

```dart
NestedScrollViewViewport({
  Key? key,
  AxisDirection axisDirection,
  AxisDirection? crossAxisDirection,
  double anchor,
  required ViewportOffset offset,
  Key? center,
  List<Widget> slivers,
  required SliverOverlapAbsorberHandle handle,
  Clip clipBehavior,
})
```

Creates a variant of [Viewport] that has a [SliverOverlapAbsorberHandle].

## 实例属性

### handle
The handle to the [SliverOverlapAbsorber] that is feeding this injector.

