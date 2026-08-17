---
title: SliverConstraints
slug: SliverConstraints-class
---

[RenderSliver] 布局所使用的不可变布局约束。

[SliverConstraints] 描述的是从接收该约束的 sliver 角度出发，视口当前的滚动状态。例如，[scrollOffset] 为零意味着该 sliver 的前导边缘在视口中可见，而不是说视口本身的滚动偏移量为零。

## 构造函数

### new

```dart
const SliverConstraints({
  required AxisDirection axisDirection,
  required GrowthDirection growthDirection,
  required ScrollDirection userScrollDirection,
  required double scrollOffset,
  required double precedingScrollExtent,
  required double overlap,
  required double remainingPaintExtent,
  required double crossAxisExtent,
  required AxisDirection crossAxisDirection,
  required double viewportMainAxisExtent,
  required double remainingCacheExtent,
  required double cacheOrigin,
})
```

用给定的信息创建 sliver 约束。

## 实例属性

### axis

no setter
测量 [scrollOffset] 和 [remainingPaintExtent] 所依据的轴。

### axisDirection

[scrollOffset] 和 [remainingPaintExtent] 增大的方向。

{@tool dartpad}
此示例展示了一个 [CustomScrollView]，[AppBar.bottom] 中的 [Radio] 按钮可以切换 [AxisDirection] 以演示不同的配置。

** See code in examples/api/lib/painting/axis_direction/axis_direction.0.dart **
{@end-tool}

### cacheOrigin

缓存区域相对于 [scrollOffset] 的起始位置。

位于视口前导边缘之前和尾随边缘之后的缓存区域内的 sliver，仍应渲染内容，因为用户滚动时它们即将变为可见。

[cacheOrigin] 描述的是 [remainingCacheExtent] 相对于 [scrollOffset] 的起始位置。缓存起点为 0 意味着该 sliver 不需要在当前 [scrollOffset] 之前提供任何内容。[cacheOrigin] 为 -250.0 意味着，即使该 sliver 可见部分的起点在给定的 [scrollOffset] 处，该 sliver 也应该从 [scrollOffset] 之前 250.0 处就开始渲染内容，以填满视口的缓存区域。

[cacheOrigin] 始终为负数或零，且永远不会超过 -[scrollOffset]。换句话说，永远不会要求某个 sliver 在其零 [scrollOffset] 之前提供内容。

另请参阅：

- [RenderViewport.cacheExtent]，其中描述了视口缓存区域的相关内容。

### crossAxisDirection

子级在交叉轴方向上应放置的方向。

通常用于垂直列表，以描述环境中的 [TextDirection] 是 [TextDirection.rtl] 还是 [TextDirection.ltr]。

### crossAxisExtent

交叉轴方向上的像素数。

对于垂直列表，这就是该 sliver 的宽度。

### growthDirection

sliver 内容的排列方向，相对于 [axisDirection] 而言。

例如，如果 [axisDirection] 是 [AxisDirection.up]，且 [growthDirection] 是 [GrowthDirection.forward]，那么一个按字母顺序排列的列表会将 A 排在底部，然后是 B、C，依此类推，Z 排在顶部；A 的底部处于滚动偏移量为零的位置，Z 的顶部处于最大滚动偏移量的位置。

如果某个视口的整体 [AxisDirection] 是 [AxisDirection.down]，那么位于绝对零偏移量之上的 sliver，其轴方向会是 [AxisDirection.up]，增长方向是 [GrowthDirection.reverse]；而位于绝对零偏移量之下的 sliver，则与该视口的轴方向相同，增长方向是 [GrowthDirection.forward]。（增长方向为反向的 sliver 仍然只会看到正的滚动偏移量；滚动偏移量本身也是反转的，绝对零点处为零，正数则朝远离该点的方向增长。）

通常，绝对零偏移量由视口的 [RenderViewport.center] 和 [RenderViewport.anchor] 属性决定。

{@macro flutter.rendering.GrowthDirection.sample}

### normalizedGrowthDirection

no setter
返回假设 [axisDirection] 为 [AxisDirection.down] 或 [AxisDirection.right] 时，[growthDirection] 应该是什么。

除非 [axisDirection] 为 [AxisDirection.up] 或 [AxisDirection.left]（此时返回相反的增长方向），否则此值与 [growthDirection] 相同。

结合 [axis] 使用时，此值有助于从不同角度理解 [axisDirection] 和 [growthDirection]。

### overlap

从 [scrollOffset] 所对应的像素开始绘制、到尚未被更早的 sliver（沿 [axisDirection] 方向）绘制过的第一个像素为止的像素数。

例如，如果前一个 sliver 的 [SliverGeometry.paintExtent] 是 100.0 像素，但 [SliverGeometry.layoutExtent] 只有 50.0 像素，那么该 sliver 的 [overlap] 就是 50.0。

除非该 sliver 自身要被固定（pinned）或浮动（floating），并希望避免出现在前一个 sliver 下方，否则通常会忽略此值。

### precedingScrollExtent

{@template flutter.rendering.SliverConstraints.precedingScrollExtent}
在该 [RenderSliver] 之前的所有 [RenderSliver] 已消耗的滚动距离。

# 边界情况

[RenderSliver] 常常会在布局发生时惰性创建其内部内容，例如 [SliverList]。在这种情况下，当 [RenderSliver] 超出视口范围时，其子级是惰性构建的，该 [RenderSliver] 没有足够信息来估算其总范围；此时，出现在惰性构建子级之后的所有 [RenderSliver]，其 [precedingScrollExtent] 都会是 [double.infinity]。这是因为，除非所有内部子级都已被创建并确定尺寸，或者提供了子级数量与估算范围，否则无法计算出总的 [SliverGeometry.scrollExtent]。一旦有足够信息可以估算所有子级的总体范围，这个无穷大的 [SliverGeometry.scrollExtent] 就会变为有限值。

[RenderSliver] 也可以合理地是无限的，意味着它们可以永远滚动内容而不会到达末端。对于出现在这个无限 [RenderSliver] 之后的所有 [RenderSliver]，它们的 [precedingScrollExtent] 都会是 [double.infinity]。
{@endtemplate}

### remainingCacheExtent

描述该 sliver 应该从 [cacheOrigin] 开始提供多少内容。

[remainingCacheExtent] 中的内容并非全部可见，其中一部分可能落在视口的缓存区域内。

每个 sliver 都应该从 [cacheOrigin] 开始布局内容，并尝试提供 [remainingCacheExtent] 所允许的尽可能多的内容。

[remainingCacheExtent] 始终大于或等于 [remainingPaintExtent]。落在 [remainingCacheExtent] 范围内、但在 [remainingPaintExtent] 范围之外的内容，当前在视口中是不可见的。

另请参阅：

- [RenderViewport.cacheExtent]，其中描述了视口缓存区域的相关内容。

### remainingPaintExtent

该 sliver 应考虑提供的内容像素数。（提供超过此值的像素是低效的。）

实际提供的像素数应在 [RenderSliver.geometry] 中以 [SliverGeometry.paintExtent] 的形式指定。

此值可能为无穷大，例如当视口是一个不受约束的 [RenderShrinkWrappingViewport] 时。

此值也可能为 0.0，例如当该 sliver 已滚出向下滚动的垂直视口底部时。

### scrollOffset

{@template flutter.rendering.SliverConstraints.scrollOffset}
该 sliver 坐标系中的滚动偏移量，对应此 sliver 在 [AxisDirection] 方向（如果 [SliverConstraints.growthDirection] 是 [GrowthDirection.forward]）或相反 [AxisDirection] 方向（如果 [SliverConstraints.growthDirection] 是 [GrowthDirection.reverse]）上最早可见部分的位置。

例如，如果 [AxisDirection] 是 [AxisDirection.down] 且 [SliverConstraints.growthDirection] 是 [GrowthDirection.forward]，那么滚动偏移量就是该 sliver 顶部已滚过视口顶部的量。

此值通常用来计算：考虑到该 sliver 起点在视口起点之上有多远，该 sliver 是否仍应通过 [SliverGeometry.paintExtent] 和 [SliverGeometry.layoutExtent] 探入视口。

对于顶部尚未越过视口顶部的 sliver，当 [AxisDirection] 是 [AxisDirection.down] 且 [SliverConstraints.growthDirection] 是 [GrowthDirection.forward] 时，[scrollOffset] 为 `0`。[scrollOffset] 为 `0` 的 sliver 集合包括所有位于视口底部以下的 sliver。

[SliverConstraints.remainingPaintExtent] 通常用于实现同样的目的：计算已滚出视口的 sliver 是否仍应从视口底部部分"探入"。

此值对应该 sliver 内容的起点还是终点，取决于 [SliverConstraints.growthDirection]。
{@endtemplate}

### userScrollDirection

用户尝试滚动的方向，相对于 [axisDirection] 和 [growthDirection] 而言。

例如，如果 [growthDirection] 是 [GrowthDirection.forward] 且 [axisDirection] 是 [AxisDirection.down]，那么 [ScrollDirection.reverse] 就意味着用户正在向下滚动，即朝滚动偏移量增大的方向滚动。

如果 _用户_ 并未在滚动，即使（例如）某个 [ScrollActivity] 正在为该位置执行动画，此值也会返回 [ScrollDirection.idle]。

一些 sliver 用此值来决定如何响应滚动偏移量的变化。例如，[RenderSliverFloatingPersistentHeader] 只有在 [userScrollDirection] 处于滚动偏移量增大方向时，才会展开浮动应用栏。

{@macro flutter.rendering.ScrollDirection.sample}

### viewportMainAxisExtent

视口在主轴方向上能够显示的像素数。

对于垂直列表，这就是该视口的高度。

## 实例方法

### asBoxConstraints

```dart
BoxConstraints asBoxConstraints({
  double minExtent = 0.0,
  double maxExtent = double.infinity,
  double? crossAxisExtent,
})
```

返回反映该 sliver 约束的 [BoxConstraints]。

`minExtent` 和 `maxExtent` 用作主轴方向上的约束。如果给定的 `crossAxisExtent` 非空，则将其用作交叉轴方向上的紧约束；否则，使用该对象自身的 [crossAxisExtent] 作为交叉轴方向的约束。

对于拥有 [RenderBox] 子级的 sliver 很有用。

### copyWith

```dart
SliverConstraints copyWith({
  AxisDirection? axisDirection,
  GrowthDirection? growthDirection,
  ScrollDirection? userScrollDirection,
  double? scrollOffset,
  double? precedingScrollExtent,
  double? overlap,
  double? remainingPaintExtent,
  double? crossAxisExtent,
  AxisDirection? crossAxisDirection,
  double? viewportMainAxisExtent,
  double? remainingCacheExtent,
  double? cacheOrigin,
})
```

创建此对象的一个副本，并用给定的值替换指定字段。
