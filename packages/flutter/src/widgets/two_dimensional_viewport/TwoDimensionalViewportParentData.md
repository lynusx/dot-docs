---
title: TwoDimensionalViewportParentData
slug: TwoDimensionalViewportParentData-class
---

[RenderTwoDimensionalViewport] 使用的父数据结构。

父数据主要描述了子级在 viewport 中的位置。[RenderTwoDimensionalViewport] 的子类必须在 [RenderTwoDimensionalViewport.layoutChildSequence] 执行期间设置 [layoutOffset]，它表示子级在 viewport 中的位置。

[paintOffset] 由 [RenderTwoDimensionalViewport] 在 [RenderTwoDimensionalViewport.layoutChildSequence] 之后计算得出。如果 RenderTwoDimensionalViewport 的子类重写了 paint 方法，应使用 [paintOffset] 来定位 viewport 中的子级，以便考虑到一个或两个维度上 [AxisDirection] 反转的情况。

## 实例属性

### isVisible

无 setter
该子级在 viewport 中是否实际可见。

例如，某个子级是否包含在 [RenderTwoDimensionalViewport.cacheExtent] 范围内但处于视图之外。

[RenderTwoDimensionalViewport.paint] 会用到此属性，以跳过对不可见子级的绘制。

### layoutOffset

在父级坐标系中绘制该子级的偏移量。

这个 [Offset] 表示 [TwoDimensionalViewport] 子级的左上角位置。

实现者必须在 [RenderTwoDimensionalViewport.layoutChildSequence] 执行期间设置此值。该方法执行完毕后，[RenderTwoDimensionalViewport] 会基于此值计算出 [paintOffset]，以考虑 [AxisDirection] 的影响。

### paintOffset

子级相对于 viewport 边界和 [AxisDirection] 的位置。

这是从父级可见左上角到子级可见左上角的距离。当 [AxisDirection] 为 [AxisDirection.down] 或 [AxisDirection.right] 时，此值与 [layoutOffset] 相同。当沿 [AxisDirection.up] 和 [AxisDirection.left] 的反方向滚动时，此值会出现偏差，以便正确地重新定位子级。

此值在 [RenderTwoDimensionalViewport.layoutChildSequence] 之后，于 [RenderTwoDimensionalViewport.updateChildPaintData] 中被设置。

如果要重写 [RenderTwoDimensionalViewport.paint]，应使用此值而非 [layoutOffset] 来定位子级。

### vicinity

子级在两个维度上的逻辑定位。

尽管子级未必严格按行和列排布，但相对定位决定了以行主序或列主序遍历子级的方式。

此值在 [RenderTwoDimensionalViewport.buildOrObtainChildFor] 中被设置。
