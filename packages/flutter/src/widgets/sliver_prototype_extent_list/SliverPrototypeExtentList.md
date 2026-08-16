---
title: SliverPrototypeExtentList
slug: SliverPrototypeExtentList-class
---

一种将其盒模型子组件排列成线性数组，并约束它们在主轴上与原型条目具有相同范围的 sliver。

_要进一步了解 sliver，参见 [CustomScrollView.slivers]。_

[SliverPrototypeExtentList] 会将其子组件从偏移量零开始、沿主轴排成一行，且不留间隙。每个子组件在主轴上被约束为与 [prototypeItem] 具有相同的范围，在交叉轴上被约束为 [SliverConstraints.crossAxisExtent]。

[SliverPrototypeExtentList] 比 [SliverList] 更高效，因为 [SliverPrototypeExtentList] 不需要布局其子组件来获取它们在主轴上的范围。它比 [SliverFixedExtentList] 更灵活一些，因为不需要以像素为单位确定合适的条目范围。

另请参阅：

- [SliverFixedExtentList]，其子组件被强制设为给定的像素范围。
- [SliverVariedExtentList]，支持范围各不相同（但事先已知）的子组件。
- [SliverList]，不要求其子组件在主轴上具有相同的范围。
- [SliverFillViewport]，它会根据 viewport 的大小来设置子组件的大小，而不管滚动视图中还有什么其他内容。

## 构造函数

### new

```dart
const SliverPrototypeExtentList({
  Key? key,
  required SliverChildDelegate delegate,
  required Widget prototypeItem,
})
```

创建一个将其盒模型子组件排列成线性数组，并约束它们在主轴上与原型条目具有相同范围的 sliver。

### builder

```dart
SliverPrototypeExtentList.builder({
  Key? key,
  required NullableIndexedWidgetBuilder itemBuilder,
  required Widget prototypeItem,
  ChildIndexGetter? findChildIndexCallback,
  int? itemCount,
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  bool addSemanticIndexes = true,
})
```

一种将其盒模型子组件排列成线性数组，并约束它们在主轴上与原型条目具有相同范围的 sliver。

该构造函数适用于子组件数量较多（甚至无限）且范围已经确定的 sliver 列表。

提供一个非 null 的 `itemCount` 可以提高 [SliverGrid] 估算最大滚动范围的能力。

`itemBuilder` 只会以大于等于零且小于 `itemCount` 的索引来调用。

{@macro flutter.widgets.ListView.builder.itemBuilder}

`prototypeItem` 参数用于确定每个条目的范围。

{@macro flutter.widgets.PageView.findChildIndexCallback}

`addAutomaticKeepAlives` 参数对应 [SliverChildBuilderDelegate.addAutomaticKeepAlives] 属性。`addRepaintBoundaries` 参数对应 [SliverChildBuilderDelegate.addRepaintBoundaries] 属性。`addSemanticIndexes` 参数对应 [SliverChildBuilderDelegate.addSemanticIndexes] 属性。

{@tool snippet}
以下示例可插入到 [CustomScrollView.slivers] 列表中，展示了数量无限、颜色深浅各异的蓝色条目：

```dart
SliverPrototypeExtentList.builder(
  prototypeItem: Container(
    alignment: Alignment.center,
    child: const Text('list item prototype'),
  ),
  itemBuilder: (BuildContext context, int index) {
    return Container(
      alignment: Alignment.center,
      color: Colors.lightBlue[100 * (index % 9)],
      child: Text('list item $index'),
    );
  },
)
```

{@end-tool}

### list

```dart
SliverPrototypeExtentList.list({
  Key? key,
  required List<Widget> children,
  required Widget prototypeItem,
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  bool addSemanticIndexes = true,
})
```

一种沿主轴将多个盒模型子组件排列成线性数组的 sliver。

该构造函数使用一组 [Widget] 列表来构建该 sliver。

`addAutomaticKeepAlives` 参数对应 [SliverChildBuilderDelegate.addAutomaticKeepAlives] 属性。`addRepaintBoundaries` 参数对应 [SliverChildBuilderDelegate.addRepaintBoundaries] 属性。`addSemanticIndexes` 参数对应 [SliverChildBuilderDelegate.addSemanticIndexes] 属性。

{@tool snippet}
以下示例可插入到 [CustomScrollView.slivers] 列表中，展示了数量无限、颜色深浅各异的蓝色条目：

```dart
SliverPrototypeExtentList.list(
  prototypeItem: const Text('Hello'),
  children: const <Widget>[
    Text('Hello'),
    Text('World!'),
  ],
);
```

{@end-tool}

## 实例属性

### prototypeItem

定义该 sliver 所有子组件在主轴上的范围。

[prototypeItem] 会在该 sliver 的其他子组件之前先进行布局，其在主轴上的大小决定了每个子组件的大小。[prototypeItem] 本质上是 [Offstage] 的：它不会被绘制，也不能响应输入。
