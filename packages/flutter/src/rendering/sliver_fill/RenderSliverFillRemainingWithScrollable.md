---
title: RenderSliverFillRemainingWithScrollable
slug: RenderSliverFillRemainingWithScrollable-class
---

一个 sliver，包含单个 box 子级，该子级内部含有一个可滚动内容，并填满视口。

[RenderSliverFillRemainingWithScrollable] 让其子级在交叉轴方向上填满视口，在主轴方向上填满视口中的剩余空间。

通常这会是视口中的最后一个 sliver，因为（顾名思义）在此 sliver 之后永远不会有多余的空间。

另请参阅：

- [NestedScrollView]，将此 sliver 用于其内层可滚动内容。
- [RenderSliverFillRemaining]，其不可滚动子级的布局方式与此组件略有不同。
- [RenderSliverFillRemainingAndOverscroll]，将过度滚动区域也纳入待填充的剩余空间。
- [RenderSliverFillViewport]，根据视口自身的大小来确定其子级的尺寸，而不管滚动视图中还有什么其他内容。
- [RenderSliverList]，在视口中显示一个由可变大小子级组成的列表。

## 构造函数

### new

```dart
RenderSliverFillRemainingWithScrollable({RenderBox? child})
```

创建一个包裹可滚动 [RenderBox] 的 [RenderSliver]，该 box 的尺寸会调整为填满视口中的剩余空间。
