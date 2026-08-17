---
title: SliverLogicalParentData
slug: SliverLogicalParentData-class
---

使用布局偏移量来定位子级的 sliver 父级所使用的父数据结构。

该数据结构针对快速布局做了优化。最适合用于预期会有大量子级、且这些子级的相对位置即使滚动偏移量变化也不会改变的父级。

## 实例属性

### layoutOffset

子级相对于零滚动偏移量的位置。

从父级 sliver 的零滚动偏移量（其 [SliverConstraints.scrollOffset] 为零的那条线）到子级最靠近该偏移量一侧的像素数。当无法确定时，[layoutOffset] 可以为空。此值会在布局之后被设置。

在典型的列表中，此值不会随父级滚动而改变。

默认为空。
