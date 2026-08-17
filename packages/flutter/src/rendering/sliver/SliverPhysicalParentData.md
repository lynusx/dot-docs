---
title: SliverPhysicalParentData
slug: SliverPhysicalParentData-class
---

使用绝对坐标来定位子级的 sliver 父级所使用的父数据结构。

例如由 [RenderViewport] 使用。

该数据结构针对快速绘制做了优化，代价是当子级改变其偏移量时，需要在布局期间做额外的工作。最适合用于预期子级数量较少的父级，尤其是那些子级相对于父级会非常高的情况。

## 实例属性

### crossAxisFlex

该 sliver 子级所使用的 [crossAxisFlex] 系数。

如果在 [SliverCrossAxisGroup] 组件之外使用，此值没有意义。

如果为空或为零，则该子级不可伸缩，自行决定其在交叉轴方向上的尺寸。如果非零，该子级在交叉轴方向上可占用的空间量，会在放置完不可伸缩的子级后，根据可伸缩子级的伸缩系数来分配剩余空间。

此值仅由 [SliverCrossAxisGroup] 组件使用，用于决定如何将其 [SliverConstraints.crossAxisExtent] 分配给各子级。

另请参阅：

- [SliverCrossAxisGroup]，沿交叉轴方向布局多个 sliver。

### paintOffset

子级相对于父级的位置。

这是从父级左上角可见角点到该 sliver 左上角可见角点的距离。

## 实例方法

### applyPaintTransform

```dart
void applyPaintTransform(Matrix4 transform)
```

将 [paintOffset] 应用到给定的 [transform] 上。

供使用 [SliverPhysicalParentData] 的 sliver 实现 [RenderObject.applyPaintTransform] 时使用。
