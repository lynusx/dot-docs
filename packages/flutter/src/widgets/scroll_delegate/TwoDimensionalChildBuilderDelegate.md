---
title: TwoDimensionalChildBuilderDelegate
slug: TwoDimensionalChildBuilderDelegate-class
---

一个使用构建器回调为 [TwoDimensionalScrollView] 提供子组件的委托。

如果 [addRepaintBoundaries] 为 true（同样是默认值），构建器回调返回的组件会自动被包裹在 [RepaintBoundary] 组件中。

另请参阅：

- [TwoDimensionalChildListDelegate]，一个类似的委托，持有显式的二维子组件数组。
- [SliverChildBuilderDelegate]，使用构建器回调在一维（而非二维）上构造子组件的委托。
- [SliverChildListDelegate]，持有一维（而非二维）显式子组件列表的委托。

## 构造函数

### new

```dart
TwoDimensionalChildBuilderDelegate({
  required TwoDimensionalIndexedWidgetBuilder builder,
  int? maxXIndex,
  int? maxYIndex,
  bool addRepaintBoundaries = true,
  bool addAutomaticKeepAlives = true,
})
```

创建一个使用给定构建器回调为 [TwoDimensionalScrollView] 提供子组件的委托。

## 实例属性

### addAutomaticKeepAlives

{@macro flutter.widgets.SliverChildBuilderDelegate.addAutomaticKeepAlives}

### addRepaintBoundaries

{@macro flutter.widgets.SliverChildBuilderDelegate.addRepaintBoundaries}

### builder

调用以按需构建子组件。

[RenderTwoDimensionalViewport.layoutChildSequence] 的实现者会调用此构建器来创建视口的子组件。对于超过 [maxXIndex] 或 [maxYIndex] 的 [ChildVicinity] 索引，默认的 [build] 实现将返回 null。可以通过重写 build 方法来改变这一默认行为。

如果被要求为不存在的 [ChildVicinity] 构建组件，必须返回 null。

如果 [addRepaintBoundaries] 为 true，该委托会将此构建器返回的子组件包裹在 [RepaintBoundary] 组件中。

### maxXIndex

无 setter
x 轴上子组件的最大 [ChildVicinity.xIndex]。

{@template flutter.widgets.twoDimensionalChildBuilderDelegate.maxIndex}
对于每个 [ChildVicinity]，子组件的相对位置都以 x、y 索引来描述，以便为视口中所有子组件提供一致的访问模式（visitor pattern）。

在表格实现的场景下，这相当直观：每一行的列数通常相同，反之亦然，各行各列依次对齐排列。

而当以更抽象的方式在二维空间中布置子组件时，某个 y 索引对应的 x 索引数量可能比另一个 y 索引更多。散点图就是一个例子：图表顶部的子组件数量可能比底部更多。

如果为 null，[RenderTwoDimensionalViewport] 的子类可以持续调用 [builder]，直到已知的每个 x、y 索引都返回 null 为止。在某些情况下，null 未必是终止结果，例如某个跨越多个索引的合并单元格的表格。具体该值在特定用例中如何应用，请参阅相应的 [TwoDimensionalViewport] 子类。

如果不为 null，该值必须大于或等于 -1，其中 -1 表示不会为 [TwoDimensionalViewport] 提供任何子组件。

如果该值发生变化，此委托将调用 [notifyListeners]，以此通知 [RenderTwoDimensionalViewport]：来自该委托的任何缓存信息均已失效。
{@endtemplate}

该值代表该二维滚动视图所有 [ChildVicinity] 中最大的 x 索引。

另请参阅：

- [RenderTwoDimensionalViewport.buildOrObtainChildFor]，最终会调用该委托以构建给定 [ChildVicinity] 处子组件的方法。

### maxYIndex

无 setter
y 轴上子组件的最大 [ChildVicinity.yIndex]。

{@macro flutter.widgets.twoDimensionalChildBuilderDelegate.maxIndex}

该值代表该二维滚动视图所有 [ChildVicinity] 中最大的 y 索引。

另请参阅：

- [RenderTwoDimensionalViewport.buildOrObtainChildFor]，最终会调用该委托以构建给定 [ChildVicinity] 处子组件的方法。
