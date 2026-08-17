---
title: RenderSliverPinnedPersistentHeader
slug: RenderSliverPinnedPersistentHeader-class
---

拥有一个 [RenderBox] 子组件的 sliver，它在正向滚动方向上永远不会滚出视口，并且最初以完整尺寸滚入，随后随着视口继续滚动而收缩。

此 sliver 会尽可能避免与其他更早出现的 sliver 重叠。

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

创建一个 sliver，当它到达视口起始位置时收缩，随后固定在那里。

## 实例属性

### showOnScreenConfiguration

指定持久页眉在调用 `showOnScreen` 时的行为。

如果设置为 null，持久页眉会将 `showOnScreen` 调用委托给其父 [RenderObject]。
