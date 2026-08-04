---
title: RenderNestedScrollViewViewport
slug: RenderNestedScrollViewViewport-class
---

The [RenderViewport] variant used by [NestedScrollView].

This viewport takes a [SliverOverlapAbsorberHandle] and notifies it any time the viewport needs to recompute its layout (e.g. when it is scrolled).

## 构造函数

### new

```dart
RenderNestedScrollViewViewport({
  AxisDirection axisDirection,
  required AxisDirection crossAxisDirection,
  required ViewportOffset offset,
  double anchor,
  List<RenderSliver>? children,
  RenderSliver? center,
  required SliverOverlapAbsorberHandle handle,
  Clip clipBehavior,
})
```

Create a variant of [RenderViewport] that has a [SliverOverlapAbsorberHandle].

## 实例属性

### handle
no setter
The object to notify when [markNeedsLayout] is called.

### handle
Setting this will trigger notifications on the new object.

