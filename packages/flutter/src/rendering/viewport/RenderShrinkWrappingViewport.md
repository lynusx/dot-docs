---
title: RenderShrinkWrappingViewport
slug: RenderShrinkWrappingViewport-class
---

一个内部尺寸大于外部尺寸、且在主轴方向上收缩包裹其子组件的渲染对象。

[RenderShrinkWrappingViewport] 根据自身尺寸和给定的 [offset] 显示其子组件的一个子集。随着偏移量的变化，通过视口可见的子组件也会不同。

[RenderShrinkWrappingViewport] 与 [RenderViewport] 的区别在于：[RenderViewport] 会扩展以填满主轴，而 [RenderShrinkWrappingViewport] 会在主轴方向上调整自身尺寸以匹配其子组件。这种收缩包裹行为开销较大，因为每当 [offset] 变化时（例如由于头部折叠），子组件乃至视口本身都可能改变尺寸。

[RenderShrinkWrappingViewport] 不能直接包含 [RenderBox] 类型的子组件。请改用例如 [RenderSliverList]、[RenderSliverFixedExtentList]、[RenderSliverGrid] 或 [RenderSliverToBoxAdapter]。

另请参阅：

- [RenderViewport]，一个不会收缩包裹其内容的视口。
- [RenderSliver]，进一步说明了 Sliver 协议。
- [RenderBox]，进一步说明了 Box 协议。
- [RenderSliverToBoxAdapter]，允许将 [RenderBox] 对象放置在 [RenderSliver] 内部（与此类相反）。

## 构造函数

### new

```dart
RenderShrinkWrappingViewport({
  AxisDirection axisDirection,
  required AxisDirection crossAxisDirection,
  required ViewportOffset offset,
  SliverPaintOrder paintOrder,
  Clip clipBehavior,
  ScrollCacheExtent? scrollCacheExtent,
  List<RenderSliver>? children,
})
```

创建一个视口（用于 [RenderSliver] 对象），该视口会收缩包裹其内容。

必须指定 [offset]。出于测试目的，可考虑传入 [ViewportOffset.zero] 或 [ViewportOffset.fixed]。
