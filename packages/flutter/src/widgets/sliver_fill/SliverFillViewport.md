---
title: SliverFillViewport
slug: SliverFillViewport-class
---

一种包含多个盒模型子组件的 sliver，每个子组件都会填满 viewport。

_要进一步了解 sliver，参见 [CustomScrollView.slivers]。_

[SliverFillViewport] 会沿主轴将其子组件排列成线性数组。每个子组件的大小都被设置为在主轴和交叉轴上都填满 viewport。

另请参阅：

- [SliverFixedExtentList]，它具有可配置的 [SliverFixedExtentList.itemExtent]。
- [SliverPrototypeExtentList]，它与 [SliverFixedExtentList] 类似，只是它使用一个原型列表项，而不是一个像素值，来定义每个条目在主轴上的范围。
- [SliverList]，它不要求子组件在主轴上具有相同的范围。

## 构造函数

### new

```dart
const SliverFillViewport({
  Key? key,
  required SliverChildDelegate delegate,
  double viewportFraction = 1.0,
  bool padEnds = true,
  bool allowImplicitScrolling = true,
})
```

创建一个盒模型子组件各自填满 viewport 的 sliver。

## 实例属性

### allowImplicitScrolling

{@macro flutter.widgets.PageView.allowImplicitScrolling}

### delegate

{@macro flutter.widgets.SliverMultiBoxAdaptorWidget.delegate}

### padEnds

是否在列表两端添加内边距。

如果该值设为 true 且 [viewportFraction] < 1.0，就会添加内边距，使得滚动到最开始或最末尾时，第一个和最后一个子 sliver 分别位于 viewport 的中央。如果该 [SliverFillViewport] 不是该主轴上唯一的组件（例如在包含多个子组件的 [CustomScrollView] 中），可能需要将该值设为 false。

如果 [viewportFraction] 大于 1，该选项不起作用。默认值为 true。

### viewportFraction

每个子组件应在主轴上填满的 viewport 比例。

如果该比例小于 1.0，就会同时显示多个子组件。如果该比例大于 1.0，每个子组件在主轴上的大小就会超过 viewport。
