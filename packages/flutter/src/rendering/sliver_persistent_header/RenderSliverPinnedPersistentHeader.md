---
title: RenderSliverPinnedPersistentHeader
slug: RenderSliverPinnedPersistentHeader-class
---

A sliver with a [RenderBox] child which never scrolls off the viewport in the positive scroll direction, and which first scrolls on at a full size but then shrinks as the viewport continues to scroll.

This sliver avoids overlapping other earlier slivers where possible.

## 构造函数

### new

```dart
RenderSliverPinnedPersistentHeader({
  RenderBox? child,
  OverScrollHeaderStretchConfiguration? stretchConfiguration,
  PersistentHeaderShowOnScreenConfiguration? showOnScreenConfiguration =
      const PersistentHeaderShowOnScreenConfiguration(),
})
```

Creates a sliver that shrinks when it hits the start of the viewport, then stays pinned there.

## 实例属性

### showOnScreenConfiguration
Specifies the persistent header's behavior when `showOnScreen` is called.

If set to null, the persistent header will delegate the `showOnScreen` call to it's parent [RenderObject].

