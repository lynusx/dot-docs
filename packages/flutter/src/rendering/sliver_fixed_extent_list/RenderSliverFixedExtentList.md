---
title: RenderSliverFixedExtentList
slug: RenderSliverFixedExtentList-class
---

一个 Sliver，以线性数组的形式排列多个在主轴方向上具有相同范围的盒子子组件。

[RenderSliverFixedExtentList] 沿主轴方向以线性数组的形式排列其子组件，从偏移量零开始，且不留间隙。每个子组件在主轴方向上都被强制设置为 [itemExtent]，在交叉轴方向上则被强制设置为 [SliverConstraints.crossAxisExtent]。

[RenderSliverFixedExtentList] 比 [RenderSliverList] 更高效，因为 [RenderSliverFixedExtentList] 无需对其子组件执行布局即可获得它们在主轴方向上的范围。

另请参阅：

- [RenderSliverList]，不要求其子组件在主轴方向上具有相同的范围。
- [RenderSliverFillViewport]，根据 [SliverConstraints.viewportMainAxisExtent] 确定 [itemExtent]。
- [RenderSliverFillRemaining]，根据 [SliverConstraints.remainingPaintExtent] 确定 [itemExtent]。

## 构造函数

### new

```dart
RenderSliverFixedExtentList({
  required RenderSliverBoxChildManager childManager,
  required double itemExtent,
})
```

创建一个包含多个盒子子组件的 Sliver，这些子组件在主轴方向上具有给定的范围。
