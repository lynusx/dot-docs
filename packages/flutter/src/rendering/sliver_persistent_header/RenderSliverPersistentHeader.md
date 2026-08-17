---
title: RenderSliverPersistentHeader
slug: RenderSliverPersistentHeader-class
---

拥有一个 [RenderBox] 子组件的 sliver 的基类，该子组件正常滚动，但当它到达视口的前缘（通常是顶部）时，会收缩至最小尺寸（[minExtent]）。

此类主要提供了一些用于管理子组件的辅助方法，具体包括：

- [layoutChild]，应用最小和最大尺寸及滚动偏移来布局子组件。通常从 [performLayout] 中调用。

- [childExtent]，将子组件的盒状布局尺寸转换为 sliver 的几何模型。

- 命中测试、绘制以及 sliver 协议的其他细节。

子类必须实现 [performLayout]、[minExtent] 和 [maxExtent]，通常还会实现 [updateChild]。

## 构造函数

### new

```dart
RenderSliverPersistentHeader({
  RenderBox? child,
  OverScrollHeaderStretchConfiguration? stretchConfiguration,
})
```

创建一个 sliver，在滚动到视口起始位置时改变其大小。

这是一个抽象类；此构造函数仅初始化 [child]。

## 实例属性

### childExtent

无 setter
子组件在主轴方向上的尺寸。

### lastOverlapsContent

无 setter
最近一次传递给 [updateChild] 的 `overlapsContent`。

### lastShrinkOffset

无 setter
最近一次传递给 [updateChild] 的 `shrinkOffset`。

### maxExtent

无 setter
此渲染对象在主轴方向上能达到的最大尺寸。

此值不应基于子组件计算。如果它发生变化，需调用 [markNeedsLayout]。

### minExtent

无 setter
此渲染对象在主轴方向上能达到的最小尺寸。

如果该值基于子组件的固有尺寸，则应在 [updateChild] 期间测量子组件，并将结果缓存后在此返回。每当子组件的固有尺寸发生变化时，都会自动调用 [updateChild] 方法。

### stretchConfiguration

定义拉伸页眉在过度滚动时用于执行 [AsyncCallback] 的参数。

如果 [stretchConfiguration] 为 null，则不会触发回调。

另请参阅：

- [SliverAppBar]，用于创建可拉伸进入过度滚动区域并触发回调函数的页眉。

## 实例方法

### childMainAxisPosition

```dart
double childMainAxisPosition(covariant RenderObject child)
```

重写
返回 sliver 前缘*可见*边缘到子组件最靠近该边缘一侧之间的距离，方向沿滚动轴。

例如，如果 [constraints] 描述此 sliver 的轴方向为 [AxisDirection.down]，则该距离是 sliver 可见部分顶部到子组件顶部之间的距离。如果子组件有部分已滚出视口顶部，则该值为负数。反之，如果 [constraints] 描述此 sliver 的轴方向为 [AxisDirection.up]，则该距离是 sliver 可见部分底部到子组件底部之间的距离。在这两种情况下，该方向都是 [SliverConstraints.scrollOffset] 增大的方向。

在子组件不可见时调用此方法是无效的。

参数必须是 [child] 属性的值。

[RenderSliverPersistentHeader] 的子类必须实现此方法。

如果没有子组件，应返回 0.0。

### layoutChild

```dart
void layoutChild(
  double scrollOffset,
  double maxExtent, {
  bool overlapsContent = false,
})
```

布局 [child]。

此方法由 [performLayout] 调用。它会应用给定的 `scrollOffset`（不必与 [constraints] 给出的偏移一致）和 `maxExtent`（不必与 [maxExtent] getter 返回的值一致）。

`overlapsContent` 参数会被传递给 [updateChild]。

### updateChild

```dart
void updateChild(double shrinkOffset, bool overlapsContent)
```

如有必要，更新子渲染对象。

在首次布局之前、每次调用 [markNeedsLayout] 时，以及每次滚动偏移发生变化时都会调用此方法。`shrinkOffset` 是 [maxExtent] 与当前尺寸之间的差值。零表示页眉已完全展开，任何大于零、直到 [maxExtent] 的数值都表示页眉已滚动了相应的量。如果 sliver 的前缘超出了其在视口内容中的正常位置，则 `overlapsContent` 参数为 true，否则为 false。如果此调用之后的 [minExtent] 大于正常情况下会留出的空间量，它仍可能绘制到其正常位置之外。

渲染对象会将自身尺寸设置为以下两者中较大的一个：(a) [maxExtent] 减去子组件的固有高度，(b) [maxExtent] 减去收缩偏移量。

当 [layoutChild] 调用此方法时，可以设置、修改或替换 [child]。（不应在 [layoutChild] 之外调用此方法。）

每当此方法会修改子组件时，都要调用 [markNeedsLayout]。
