---
title: RenderViewport
slug: RenderViewport-class
---

一个内部尺寸大于外部尺寸的渲染对象。

[RenderViewport] 是滚动机制中真正承担视觉工作的部分。它根据自身尺寸和给定的 [offset] 显示其子组件的一个子集。随着偏移量的变化，通过视口可见的子组件也会不同。

[RenderViewport] 在单一共享的 [Axis] 上承载一个双向的 Sliver 列表，以 [center] Sliver 为锚点，该 Sliver 位于零滚动偏移量处。center 组件在视口中的显示位置由 [anchor] 属性决定。

在子组件列表中位于 [center] 之前的 Sliver，会以与 [axisDirection] 相反的方向、从 [center] 开始按逆序排列。例如，如果 [axisDirection] 为 [AxisDirection.down]，则 [center] 之前的第一个 Sliver 会被放置在 [center] 上方。在子组件列表中位于 [center] 之后的 Sliver，则按 [axisDirection] 的顺序依次排列。例如，在前述场景中，[center] 之后的第一个 Sliver 会被放置在 [center] 下方。

{@macro flutter.rendering.GrowthDirection.sample}

[RenderViewport] 不能直接包含 [RenderBox] 类型的子组件。请改用例如 [RenderSliverList]、[RenderSliverFixedExtentList]、[RenderSliverGrid] 或 [RenderSliverToBoxAdapter]。

另请参阅：

- [RenderSliver]，进一步说明了 Sliver 协议。
- [RenderBox]，进一步说明了 Box 协议。
- [RenderSliverToBoxAdapter]，允许将 [RenderBox] 对象放置在 [RenderSliver] 内部（与此类相反）。
- [RenderShrinkWrappingViewport]，[RenderViewport] 的一个变体，会在主轴方向上收缩包裹其内容。

## 构造函数

### new

```dart
RenderViewport({
  AxisDirection axisDirection,
  required AxisDirection crossAxisDirection,
  required ViewportOffset offset,
  double anchor = 0.0,
  List<RenderSliver>? children,
  RenderSliver? center,
  double? cacheExtent,
  CacheExtentStyle cacheExtentStyle,
  ScrollCacheExtent? scrollCacheExtent,
  SliverPaintOrder paintOrder,
  Clip clipBehavior,
})
```

创建一个用于 [RenderSliver] 对象的视口。

如果未指定 [center]，则使用 `children` 列表中的第一个子组件（如果有的话）。

必须指定 [offset]。出于测试目的，可考虑传入 [ViewportOffset.zero] 或 [ViewportOffset.fixed]。

## 静态属性

### excludeFromScrolling

当 [RenderAbstractViewport] 之下的顶层 [SemanticsNode] 被标记为 [excludeFromScrolling] 时，出于语义化目的，该节点将不属于可滚动区域的一部分。

此行为仅在 [RenderAbstractViewport] 为其 [SemanticsConfiguration] 标记了 [useTwoPaneSemantics] 时才生效。否则，[excludeFromScrolling] 标记将被忽略。

举例来说，一个即使用户已滚动经过、仍停留在屏幕上的 [RenderSliver]（例如固定的应用栏）可以为其 [SemanticsNode] 标记 [excludeFromScrolling]，以表明它不应再被视为与滚动相关的语义化操作的一部分。

### useTwoPaneSemantics

如果 [RenderAbstractViewport] 重写了 [RenderObject.describeSemanticsConfiguration]，为其 [SemanticsConfiguration] 添加了 [SemanticsTag] 类型的 [useTwoPaneSemantics]，则会使用两个语义化节点来表示该视口及其关联的滚动操作。

需要两个语义化节点（一个内部节点和一个外部节点），是为了能够（通过 [excludeFromScrolling] 标记）将某些子节点从可滚动区域中排除，以满足语义化需求：应从滚动中排除的子组件的 [SemanticsNode] 将附加到外部节点上。语义化滚动操作以及可滚动子组件的 [SemanticsNode] 将附加到内部节点上，而内部节点本身是外部节点的子节点。

另请参阅：

- [RenderViewportBase.describeSemanticsConfiguration]，会为其 [SemanticsConfiguration] 添加此标记。

## 实例属性

### anchor

无设置器
零滚动偏移量的相对位置。

举例来说，如果 [anchor] 为 0.5 且 [axisDirection] 为 [AxisDirection.down] 或 [AxisDirection.up]，则零滚动偏移量在视口内垂直居中。如果 [anchor] 为 1.0 且 [axisDirection] 为 [AxisDirection.right]，则零滚动偏移量位于视口的左边缘。

{@macro flutter.rendering.GrowthDirection.sample}

### center

无设置器
[GrowthDirection.forward] 生长方向上的第一个子组件。

当 [offset] 的 [ViewportOffset.pixels] 为 `0` 时，该子组件将处于由 [anchor] 定义的位置。

[center] 之后的子组件将相对于 [center]、沿 [axisDirection] 方向排列。

[center] 之前的子组件将相对于 [center]、沿 [axisDirection] 的反方向排列。这些位于 [center] 之上的子组件的生长方向为 [GrowthDirection.reverse]。

[center] 必须是该视口的直接子组件。

{@macro flutter.rendering.GrowthDirection.sample}
