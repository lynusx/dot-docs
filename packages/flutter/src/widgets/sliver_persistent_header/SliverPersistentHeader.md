---
title: SliverPersistentHeader
slug: SliverPersistentHeader-class
---

一种当滚动到与其 [GrowthDirection] 相反一侧的 viewport 边缘时大小会发生变化的 sliver。

在没有居中 sliver 的普通 [CustomScrollView] 中，该 sliver 会在滚动到 viewport 前缘时改变大小。

这是 [SliverAppBar] 用于实现其收缩/增长效果的布局基础组件。

_要进一步了解 sliver，参见 [CustomScrollView.slivers]。_

## 构造函数

### new

```dart
const SliverPersistentHeader({
  Key? key,
  required SliverPersistentHeaderDelegate delegate,
  bool pinned = false,
  bool floating = false,
})
```

创建一个在滚动到 viewport 起始位置时会改变大小的 sliver。

## 实例属性

### delegate

该 sliver 布局的配置。

该 delegate 提供以下信息：

- 该 sliver 的最小和最大尺寸。

- 用于生成该 sliver 各组件的 builder。

- 如果 [floating] 为 true，还包括滚动偏移量吸附的相关指令。

### floating

当用户反向滚动时，该头部是否应立即再次增长。

如果该值为 false，头部只有在用户滚动到包含该 sliver 的 viewport 部分时才会再次增长。

除非 [floating] 为 true，否则会忽略 [delegate] 的 [SliverPersistentHeaderDelegate.snapConfiguration]。

### pinned

该头部一旦达到最小尺寸后，是否应固定在 viewport 的起始位置。

如果该值为 false，头部收缩到最小范围后仍会继续滚出屏幕。
