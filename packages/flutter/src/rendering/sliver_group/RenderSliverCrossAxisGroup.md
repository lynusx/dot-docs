---
title: RenderSliverCrossAxisGroup
slug: RenderSliverCrossAxisGroup-class
---

沿交叉轴方向将多个 sliver 子项排列成线性数组的 sliver。

由于视口在交叉轴方向上的范围是有限的，这段范围会被划分并分配给各个子 sliver。

划分交叉轴范围的算法如下：每个组件都关联着一个 [SliverPhysicalParentData.crossAxisFlex] 值。首先布局所有 flex 为 0 或 null 的 sliver，此时这些 sliver 会自行确定要占用多少交叉轴范围。例如，[SliverConstrainedCrossAxis] 就是一个将自身 flex 设为 0 的组件。然后 [RenderSliverCrossAxisGroup] 会按各子项 flex 系数的比例，将剩余空间划分给其余所有子项。默认情况下，[SliverCrossAxisGroup] 的子项 flex 系数都设为 1，但也可以通过 [SliverCrossAxisExpanded] 组件指定不同的 flex 系数。
