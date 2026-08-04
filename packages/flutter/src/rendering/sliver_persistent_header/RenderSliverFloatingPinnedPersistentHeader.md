---
title: RenderSliverFloatingPinnedPersistentHeader
slug: RenderSliverFloatingPinnedPersistentHeader-class
---

A sliver with a [RenderBox] child which shrinks and then remains pinned to the start of the viewport like a [RenderSliverPinnedPersistentHeader], but immediately grows when the user scrolls in the reverse direction.

See also:

- [RenderSliverFloatingPersistentHeader], which is similar but scrolls off the top rather than sticking to it.

## 构造函数

### new

```dart
RenderSliverFloatingPinnedPersistentHeader({
  RenderBox? child,
  TickerProvider? vsync,
  FloatingHeaderSnapConfiguration? snapConfiguration,
  OverScrollHeaderStretchConfiguration? stretchConfiguration,
  PersistentHeaderShowOnScreenConfiguration? showOnScreenConfiguration,
})
```

Creates a sliver that shrinks when it hits the start of the viewport, then stays pinned there, and grows immediately when the user reverses the scroll direction.

