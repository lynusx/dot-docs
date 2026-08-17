---
title: RenderSliverFillViewport
slug: RenderSliverFillViewport-class
---

一个 sliver，包含多个各自填满视口的 box 子级。

[RenderSliverFillViewport] 沿主轴方向将其子级排列成一个线性数组。每个子级的尺寸都会调整为在主轴和交叉轴方向上都填满视口。可以提供 [viewportFraction] 系数，将子级尺寸调整为视口主轴维度的某个倍数（通常是小于 1.0 的分数）。

另请参阅：

- [RenderSliverFillRemaining]，根据剩余空间而非视口本身来确定子级的尺寸。
- [RenderSliverFixedExtentList]，拥有可配置的 [itemExtent]。
- [RenderSliverList]，不要求其子级在主轴方向上拥有相同的尺寸。

## 构造函数

### new

```dart
RenderSliverFillViewport({
  required RenderSliverBoxChildManager childManager,
  double viewportFraction = 1.0,
  bool allowImplicitScrolling = true,
})
```

创建一个 sliver，包含多个各自填满视口的 box 子级。

## 实例属性

### allowImplicitScrolling

no setter
{@macro flutter.widgets.PageView.allowImplicitScrolling}

这通常由屏幕阅读器等辅助技术使用。

### viewportFraction

no setter
每个子级在主轴方向上应填满的视口比例。

如果此比例小于 1.0，会同时显示多个子级。如果此比例大于 1.0，每个子级在主轴方向上都会大于视口本身。
