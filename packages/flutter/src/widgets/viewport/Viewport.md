---
title: Viewport
slug: Viewport-class
---

一个组件，通过它可以查看更大内容中的某一部分，通常与 [Scrollable] 结合使用。

[Viewport] 是滚动机制中的视觉核心。它会根据自身的尺寸和给定的 [offset]，显示其子组件的一个子集。随着 offset 变化，通过该视口可见的子组件也会随之变化。

[Viewport] 承载着一份双向的 sliver 列表，以一个 [center] sliver 为锚点，该 sliver 被放置在滚动偏移为零的位置。center 组件会根据 [anchor] 属性在视口中显示。

在子组件列表中位于 [center] 之前的 sliver，会从 [center] 开始，以与 [axisDirection] 相反的方向逆序显示。例如，如果 [axisDirection] 为 [AxisDirection.down]，则 [center] 之前的第一个 sliver 会被放置在 [center] 上方。在子组件列表中位于 [center] 之后的 sliver，则按 [axisDirection] 的方向顺序放置。例如，在前述场景中，[center] 之后的第一个 sliver 会被放置在 [center] 下方。

[Viewport] 不能直接包含 box 类型的子组件。作为替代，可以使用例如 [SliverList]、[SliverFixedExtentList]、[SliverGrid] 或 [SliverToBoxAdapter]。

另请参阅：

- [ListView]、[PageView]、[GridView] 和 [CustomScrollView]：它们将 [Scrollable] 和 [Viewport] 组合成了更易于使用的组件。
- [SliverToBoxAdapter]：允许把 box 类型的组件放置在 sliver 上下文中（与本组件的作用相反）。
- [ShrinkWrappingViewport]：[Viewport] 的一个变体，会沿主轴方向对其内容进行收缩包裹。
- [ViewportElementMixin]：应混入（mixin）视口类组件所使用的 [Element] 类型中，以正确处理滚动通知。

## 构造函数

### new

```dart
Viewport({
  Key? key,
  AxisDirection axisDirection = AxisDirection.down,
  AxisDirection? crossAxisDirection,
  double anchor = 0.0,
  required ViewportOffset offset,
  Key? center,
  double? cacheExtent,
  CacheExtentStyle cacheExtentStyle = CacheExtentStyle.pixel,
  ScrollCacheExtent? scrollCacheExtent,
  SliverPaintOrder paintOrder = SliverPaintOrder.firstIsTop,
  Clip clipBehavior = Clip.hardEdge,
  List<Widget> slivers = const <Widget>[],
})
```

创建一个内部空间比外观看起来更大的组件。

该视口会监听 [offset]，这意味着当 [offset] 变化时，你无需重建该组件。

## 静态方法

### getDefaultCrossAxisDirection

```dart
AxisDirection getDefaultCrossAxisDirection(
  BuildContext context,
  AxisDirection axisDirection,
)
```

给定一个 [BuildContext] 和一个 [AxisDirection]，确定正确的交叉轴方向。

如果 `axisDirection` 是竖直方向，则该结果取决于 [Directionality]；否则，默认的交叉轴方向为向下。

## 实例属性

### anchor

滚动偏移为零位置的相对位置。

例如，如果 [anchor] 为 0.5，且 [axisDirection] 为 [AxisDirection.down] 或 [AxisDirection.up]，那么滚动偏移为零的位置会在视口内垂直居中。如果 [anchor] 为 1.0，且 [axisDirection] 为 [AxisDirection.right]，那么滚动偏移为零的位置会在视口的左边缘。

{@macro flutter.rendering.GrowthDirection.sample}

### axisDirection

[offset] 的 [ViewportOffset.pixels] 增大的方向。

例如，如果 [axisDirection] 为 [AxisDirection.down]，那么滚动偏移为零时位于视口顶部，并随偏移增大向视口底部移动。

### cacheExtent

{@macro flutter.rendering.RenderViewportBase.cacheExtent}

另请参阅：

- [cacheExtentStyle]：控制 [cacheExtent] 所使用的单位。

### cacheExtentStyle

{@macro flutter.rendering.RenderViewportBase.cacheExtentStyle}

### center

[GrowthDirection.forward] 增长方向上的第一个子组件。

位于 [center] 之后的子组件会相对于 [center]，沿 [axisDirection] 方向放置。位于 [center] 之前的子组件会相对于 [center]，沿 [axisDirection] 的反方向放置。

[center] 必须是该视口某个子组件的 key。

{@macro flutter.rendering.GrowthDirection.sample}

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
