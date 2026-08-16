---
title: ShrinkWrappingViewport
slug: ShrinkWrappingViewport-class
---

一个内部空间比外观看起来更大、并在主轴方向上对其子组件进行收缩包裹（shrink wrap）的组件。

[ShrinkWrappingViewport] 会根据自身的尺寸和给定的 [offset]，显示其子组件的一个子集。随着 offset 变化，通过该视口可见的子组件也会随之变化。

[ShrinkWrappingViewport] 与 [Viewport] 的区别在于：[Viewport] 会在主轴方向上扩展以填满可用空间，而 [ShrinkWrappingViewport] 会调整自身尺寸以匹配其子组件在主轴方向上的尺寸。这种收缩包裹行为的开销较大，因为每当 [offset] 变化时（例如由于头部折叠），子组件乃至视口本身的尺寸都可能发生变化。

[ShrinkWrappingViewport] 不能直接包含 box 类型的子组件。作为替代，可以使用例如 [SliverList]、[SliverFixedExtentList]、[SliverGrid] 或 [SliverToBoxAdapter]。

另请参阅：

- [ListView]、[PageView]、[GridView] 和 [CustomScrollView]：它们将 [Scrollable] 和 [ShrinkWrappingViewport] 组合成了更易于使用的组件。
- [SliverToBoxAdapter]：允许把 box 类型的组件放置在 sliver 上下文中（与本组件的作用相反）。
- [Viewport]：一个不对其内容进行收缩包裹的视口。

## 构造函数

### new

```dart
const ShrinkWrappingViewport({
  Key? key,
  AxisDirection axisDirection = AxisDirection.down,
  AxisDirection? crossAxisDirection,
  required ViewportOffset offset,
  SliverPaintOrder paintOrder = SliverPaintOrder.firstIsTop,
  Clip clipBehavior = Clip.hardEdge,
  double? cacheExtent,
  CacheExtentStyle cacheExtentStyle = CacheExtentStyle.pixel,
  ScrollCacheExtent? scrollCacheExtent,
  List<Widget> slivers = const <Widget>[],
})
```

创建一个内部空间比外观看起来更大、并在主轴方向上对其子组件进行收缩包裹的组件。

该视口会监听 [offset]，这意味着当 [offset] 变化时，你无需重建该组件。

## 实例属性

### axisDirection

[offset] 的 [ViewportOffset.pixels] 增大的方向。

例如，如果 [axisDirection] 为 [AxisDirection.down]，那么滚动偏移为零时位于视口顶部，并随偏移增大向视口底部移动。

### cacheExtent

{@macro flutter.rendering.RenderViewportBase.cacheExtent}

另请参阅：

- [cacheExtentStyle]：控制 [cacheExtent] 所使用的单位。

### cacheExtentStyle

{@macro flutter.rendering.RenderViewportBase.cacheExtentStyle}

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.hardEdge]。

### crossAxisDirection

子组件在交叉轴方向上应布局的方向。

如果 [axisDirection] 为 [AxisDirection.down] 或 [AxisDirection.up]，当环境中的 [Directionality] 为 [TextDirection.rtl] 时，该属性默认为 [AxisDirection.left]；当环境中的 [Directionality] 为 [TextDirection.ltr] 时，默认为 [AxisDirection.right]。

如果 [axisDirection] 为 [AxisDirection.left] 或 [AxisDirection.right]，该属性默认为 [AxisDirection.down]。

### offset

视口内应显示内容的哪一部分。

[ViewportOffset.pixels] 的值决定了视口用来选择显示哪部分内容的滚动偏移量。当用户滚动视口时，该值会发生变化，从而改变所显示的内容。

通常为一个 [ScrollPosition]。

### paintOrder

{@macro flutter.rendering.RenderViewportBase.paintOrder}

默认为 [SliverPaintOrder.firstIsTop]。

### scrollCacheExtent

{@macro flutter.rendering.RenderViewportBase.scrollCacheExtent}
