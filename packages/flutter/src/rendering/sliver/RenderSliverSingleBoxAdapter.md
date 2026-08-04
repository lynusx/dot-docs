---
title: RenderSliverSingleBoxAdapter
slug: RenderSliverSingleBoxAdapter-class
---

An abstract class for [RenderSliver]s that contains a single [RenderBox].

See also:

- [RenderSliver], which explains more about the Sliver protocol.
- [RenderBox], which explains more about the Box protocol.
- [RenderSliverToBoxAdapter], which extends this class to size the child according to its preferred size.
- [RenderSliverFillRemaining], which extends this class to size the child to fill the remaining space in the viewport.

## 构造函数

### new

```dart
RenderSliverSingleBoxAdapter({RenderBox? child})
```

Creates a [RenderSliver] that wraps a [RenderBox].

## 实例方法

### setChildParentData

```dart
void setChildParentData(
  RenderObject child,
  SliverConstraints constraints,
  SliverGeometry geometry,
)
```

Sets the [SliverPhysicalParentData.paintOffset] for the given child according to the [SliverConstraints.axisDirection] and [SliverConstraints.growthDirection] and the given geometry.

