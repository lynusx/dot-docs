---
title: RenderSliverFillRemainingAndOverscroll
slug: RenderSliverFillRemainingAndOverscroll-class
---

一个 sliver，包含单个不可滚动的 box 子级，填满视口中的剩余空间（包括任何过度滚动区域）。

[RenderSliverFillRemainingAndOverscroll] 让其子级在交叉轴方向上填满视口，在主轴方向上填满包含过度滚动区域在内的视口剩余空间。

通常这会是视口中的最后一个 sliver，因为（顾名思义）在此 sliver 之后永远不会有多余的空间。

另请参阅：

- [RenderSliverFillRemainingWithScrollable]，其可滚动子级的布局不包含过度滚动。
- [RenderSliverFillRemaining]，其不可滚动子级的布局不包含过度滚动。
- [RenderSliverFillViewport]，根据视口自身的大小来确定其子级的尺寸，而不管滚动视图中还有什么其他内容。
- [RenderSliverList]，在视口中显示一个由可变大小子级组成的列表。

## 构造函数

### new

```dart
RenderSliverFillRemainingAndOverscroll({RenderBox? child})
```

创建一个包裹不可滚动 [RenderBox] 的 [RenderSliver]，该 box 的尺寸会调整为填满视口中的剩余空间及任何过度滚动区域。
