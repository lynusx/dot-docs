---
title: RenderSliverSingleBoxAdapter
slug: RenderSliverSingleBoxAdapter-class
---

一个抽象类，用于包含单个 [RenderBox] 的 [RenderSliver]。

另请参阅：

- [RenderSliver]，其中详细说明了 sliver 协议。
- [RenderBox]，其中详细说明了 box 协议。
- [RenderSliverToBoxAdapter]，此类的扩展，按子级的首选尺寸来确定其大小。
- [RenderSliverFillRemaining]，此类的扩展，让子级尺寸填满视口中的剩余空间。

## 构造函数

### new

```dart
RenderSliverSingleBoxAdapter({RenderBox? child})
```

创建一个包裹 [RenderBox] 的 [RenderSliver]。

## 实例方法

### setChildParentData

```dart
void setChildParentData(
  RenderObject child,
  SliverConstraints constraints,
  SliverGeometry geometry,
)
```

根据 [SliverConstraints.axisDirection]、[SliverConstraints.growthDirection] 以及给定的 geometry，为给定子级设置 [SliverPhysicalParentData.paintOffset]。
