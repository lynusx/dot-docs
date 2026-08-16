---
title: SliverCrossAxisGroup
slug: SliverCrossAxisGroup-class
---

一个沿横轴以线性数组方式排列多个 sliver 子组件的 sliver。

## 布局算法

_本节描述了框架如何使 [RenderSliverCrossAxisGroup] 对其子组件进行定位。_

[RenderSliverCrossAxisGroup] 的布局分为四个步骤：

1. 对 flex 因子为 null 或 0 的每个子组件进行布局，其横轴约束为布局完之前所有 sliver 后剩余的横轴空间。flex 因子为 null 或 0 的 sliver 应自行决定其 [SliverGeometry.crossAxisExtent]。例如，[SliverConstrainedCrossAxis] 组件会在 [SliverConstrainedCrossAxis.maxExtent] 和 [SliverConstraints.crossAxisExtent] 之间取较小者。2. 按 flex 因子的比例，将剩余的横轴空间分配给 flex 因子非零的子组件。例如，flex 因子为 2.0 的子组件获得的横轴空间将是 flex 因子为 1.0 的子组件的两倍。3. 使用上一步分配到的横轴约束对剩余的每个子组件进行布局。4. 将几何信息设置为 [SliverGeometry.scrollExtent] 最长的那个子组件的几何信息，并将 [SliverGeometry.crossAxisExtent] 调整为 [SliverConstraints.crossAxisExtent]。

{@tool dartpad}
在此示例中，[SliverCrossAxisGroup] 对其三个 [children] 进行了大小调整：第一个普通的 [SliverList] 的 flex 因子为 1，第二个 [SliverConstrainedCrossAxis] 的 flex 因子为 0、最大横轴范围为 200.0，第三个 [SliverCrossAxisExpanded] 的 flex 因子为 2。

** See code in examples/api/lib/widgets/sliver/sliver_cross_axis_group.0.dart **
{@end-tool}

另请参阅：

- [SliverCrossAxisExpanded]：用于为组件设置 flex 值的 [ParentDataWidget]。
- [SliverConstrainedCrossAxis]：用于设置约束组件范围的 [RenderObjectWidget]。
- [SliverMainAxisGroup]：用于沿主轴排列多个 sliver 的 [RenderObjectWidget]。

## 构造函数

### new

```dart
const SliverCrossAxisGroup({Key? key, required List<Widget> slivers})
```

创建一个沿横轴以线性数组方式排列 sliver 子组件的 sliver。
