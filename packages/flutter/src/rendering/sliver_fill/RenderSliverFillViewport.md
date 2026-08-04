---
title: RenderSliverFillViewport
slug: RenderSliverFillViewport-class
---

A sliver that contains multiple box children that each fill the viewport.

[RenderSliverFillViewport] places its children in a linear array along the main axis. Each child is sized to fill the viewport, both in the main and cross axis. A [viewportFraction] factor can be provided to size the children to a multiple of the viewport's main axis dimension (typically a fraction less than 1.0).

See also:

- [RenderSliverFillRemaining], which sizes the children based on the remaining space rather than the viewport itself.
- [RenderSliverFixedExtentList], which has a configurable [itemExtent].
- [RenderSliverList], which does not require its children to have the same extent in the main axis.

## 构造函数

### new

```dart
RenderSliverFillViewport({
  required RenderSliverBoxChildManager childManager,
  double viewportFraction = 1.0,
  bool allowImplicitScrolling = true,
})
```

Creates a sliver that contains multiple box children that each fill the viewport.

## 实例属性

### allowImplicitScrolling
no setter
{@macro flutter.widgets.PageView.allowImplicitScrolling}

This is typically used by assistive technologies, such as screen readers.

### viewportFraction
no setter
The fraction of the viewport that each child should fill in the main axis.

If this fraction is less than 1.0, more than one child will be visible at once. If this fraction is greater than 1.0, each child will be larger than the viewport in the main axis.

