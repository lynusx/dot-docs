---
title: SliverMainAxisGroup
slug: SliverMainAxisGroup-class
---

一个沿主轴依次排列多个 sliver 子组件的 sliver。

## 布局算法

_本节描述了框架如何使 [RenderSliverMainAxisGroup] 对其子组件进行定位。_

[RenderSliverMainAxisGroup] 的布局分为四个步骤：

1. 维护一个偏移量变量，用于记录目前为止已布局的所有 sliver 的总 [SliverGeometry.scrollExtent]。2. 为确定下一个待布局 sliver 子组件的约束，计算从 0.0 到该偏移量变量所占用的绘制范围，并将其从 [SliverConstraints.remainingPaintExtent] 中减去，作为该子组件的 [SliverConstraints.remainingPaintExtent]。对于 [SliverConstraints.scrollOffset]，取给定约束的值减去该偏移量变量，若结果为负则取 0.0。3. 布局完所有 sliver 后，该偏移量变量即代表该 sliver 组的总 [SliverGeometry.scrollExtent]。由于特殊的 sliver 有可能尝试在该 sliver 组滚动范围的边界之外进行绘制（参见 [SliverPersistentHeader]），因此我们必须进行第二遍处理，设置 [SliverPhysicalParentData.paintOffset]，以确保其位于该 sliver 组的边界之内。4. 最后，使用根据约束和 [SliverGeometry.scrollExtent] 计算出的总 [SliverGeometry.scrollExtent]、[SliverGeometry.paintExtent] 以及 [SliverGeometry.maxPaintExtent] 来设置 [RenderSliverMainAxisGroup.geometry]。

{@tool dartpad}
在此示例中，[CustomScrollView] 渲染了一个包含若干内容的 [SliverMainAxisGroup] 和 [SliverToBoxAdapter]。该 [SliverMainAxisGroup] 渲染了一个 [SliverAppBar]、[SliverList] 和 [SliverToBoxAdapter]。请注意，当该 [SliverMainAxisGroup] 移出视图时，其中固定（pinned）的 [SliverAppBar] 也会随之移出视图。

** See code in examples/api/lib/widgets/sliver/sliver_main_axis_group.0.dart **
{@end-tool}

另请参阅：

- [SliverPersistentHeader]：一个 [RenderObjectWidget]，可能需要调整其 [SliverPhysicalParentData.paintOffset]，以使其适应 [SliverMainAxisGroup] 计算出的 [SliverGeometry.scrollExtent]。
- [SliverCrossAxisGroup]：用于沿横轴排列多个 sliver 的 [RenderObjectWidget]。

## 构造函数

### new

```dart
const SliverMainAxisGroup({Key? key, required List<Widget> slivers})
```

创建一个沿主轴以线性数组方式排列 sliver 子组件的 sliver。
