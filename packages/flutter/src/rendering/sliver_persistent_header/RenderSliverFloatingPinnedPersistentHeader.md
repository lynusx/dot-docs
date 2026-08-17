---
title: RenderSliverFloatingPinnedPersistentHeader
slug: RenderSliverFloatingPinnedPersistentHeader-class
---

拥有一个 [RenderBox] 子组件的 sliver，其收缩后固定在视口起始位置的方式与 [RenderSliverPinnedPersistentHeader] 相同，但当用户反向滚动时会立即增长。

另请参阅：

- [RenderSliverFloatingPersistentHeader]，与此类似，但它会从顶部滚出视口而不是固定在那里。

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

创建一个 sliver，当它到达视口起始位置时收缩，随后固定在那里，并在用户反向滚动时立即增长。
