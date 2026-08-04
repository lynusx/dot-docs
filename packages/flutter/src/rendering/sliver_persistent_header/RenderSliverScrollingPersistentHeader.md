---
title: RenderSliverScrollingPersistentHeader
slug: RenderSliverScrollingPersistentHeader-class
---

A sliver with a [RenderBox] child which scrolls normally, except that when it hits the leading edge (typically the top) of the viewport, it shrinks to a minimum size before continuing to scroll.

This sliver makes no effort to avoid overlapping other content.

## 构造函数

### new

```dart
RenderSliverScrollingPersistentHeader({
  RenderBox? child,
  OverScrollHeaderStretchConfiguration? stretchConfiguration,
})
```

Creates a sliver that shrinks when it hits the start of the viewport, then scrolls off.

## 实例方法

### updateGeometry

```dart
double updateGeometry()
```

Updates [geometry], and returns the new value for [childMainAxisPosition].

This is used by [performLayout].

