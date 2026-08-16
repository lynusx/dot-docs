---
title: SliverVariedExtentList
slug: SliverVariedExtentList-class
---

一个将其盒模型子组件以线性数组方式排列、并约束它们具有由 [itemExtentBuilder] 返回的对应范围的 sliver。

_要了解关于 sliver 的更多信息，请参阅 [CustomScrollView.slivers]。_

[SliverVariedExtentList] 会将其子组件沿主轴排成一行，从偏移量 0 开始且不留间隙。每个子组件在主轴方向上被约束为对应的范围，在横轴方向上被约束为 [SliverConstraints.crossAxisExtent]。

[SliverVariedExtentList] 比 [SliverList] 更高效，因为它无需对其子组件进行布局即可获得它们在主轴方向上的范围。它比 [SliverFixedExtentList] 更灵活一些，因为它允许子组件具有不同的范围。

另请参阅：

- [SliverFixedExtentList]：其子组件被强制设置为给定的像素范围。
- [SliverPrototypeExtentList]：与 [SliverFixedExtentList] 类似，但它使用一个原型列表项而非像素值来定义每一项在主轴方向上的范围。
- [SliverList]：不要求其子组件在主轴方向上具有相同的范围。
- [SliverFillViewport]：根据视口的大小来调整其子组件的大小，而不受滚动视图中其他内容的影响。

## 构造函数

### new

```dart
const SliverVariedExtentList({
  Key? key,
  required SliverChildDelegate delegate,
  required ItemExtentBuilder itemExtentBuilder,
})
```

创建一个将具有相同主轴范围的盒模型子组件以线性数组方式排列的 sliver。

### builder

```dart
SliverVariedExtentList.builder({
  Key? key,
  required NullableIndexedWidgetBuilder itemBuilder,
  required ItemExtentBuilder itemExtentBuilder,
  ChildIndexGetter? findChildIndexCallback,
  int? itemCount,
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  bool addSemanticIndexes = true,
})
```

一个沿主轴以线性数组方式排列多个盒模型子组件的 sliver。

[SliverVariedExtentList] 会将其子组件沿主轴以线性数组方式排列，从偏移量 0 开始且不留间隙。每个子组件在主轴方向上被强制设置为 [itemExtentBuilder] 返回的范围，在横轴方向上被强制设置为 [SliverConstraints.crossAxisExtent]。

该构造函数适用于子组件数量庞大（甚至无限）且其范围已经确定的 sliver 列表。

提供非空的 `itemCount` 能提升 [SliverVariedExtentList] 估算最大滚动范围的能力。

### list

```dart
SliverVariedExtentList.list({
  Key? key,
  required List<Widget> children,
  required ItemExtentBuilder itemExtentBuilder,
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  bool addSemanticIndexes = true,
})
```

一个沿主轴以线性数组方式排列多个盒模型子组件的 sliver。

[SliverVariedExtentList] 会将其子组件沿主轴以线性数组方式排列，从偏移量 0 开始且不留间隙。每个子组件在主轴方向上被强制设置为 [itemExtentBuilder] 返回的范围，在横轴方向上被强制设置为 [SliverConstraints.crossAxisExtent]。

该构造函数使用一个 [Widget] 列表来构建该 sliver。

## 实例属性

### itemExtentBuilder

子组件的范围构建器。

如果被要求为超出现有数量的索引构建项目范围，应返回 null。
