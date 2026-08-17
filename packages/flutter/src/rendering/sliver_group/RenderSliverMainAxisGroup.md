---
title: RenderSliverMainAxisGroup
slug: RenderSliverMainAxisGroup-class
---

沿主轴方向将多个 sliver 子项排列成线性数组的 sliver。

布局算法会逐个对 sliver 进行布局。如果某个 sliver 位于视口顶部或顶部以上，就会传入一个非零的 [SliverConstraints.scrollOffset]，以告知该 sliver 应从主轴上的哪个位置开始布局。对于排在它之后的 sliver，则会计算目前已占用的空间量，将其作为 [SliverPhysicalParentData.paintOffset]，并将 [SliverConstraints.remainingPaintExtent] 作为约束传入。

最后，该 sliver 还会按需调整子项的 [SliverPhysicalParentData.paintOffset]，以确保所有子 sliver 都在该组的总滚动范围内被绘制。这种情况可能出现在 [SliverPersistentHeader] 这类 sliver 上——当它被固定（pinned）时，无论滚动偏移量是多少，都会将自身定位在 [Viewport] 顶部。
