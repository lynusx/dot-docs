---
title: SliverFixedExtentList
slug: SliverFixedExtentList-class
---

一个将多个具有相同主轴范围的盒模型子组件以线性数组方式排列的 sliver。

_要了解关于 sliver 的更多信息，请参阅 [CustomScrollView.slivers]。_

[SliverFixedExtentList] 会将其子组件沿主轴以线性数组方式排列，从偏移量 0 开始且不留间隙。每个子组件在主轴方向上被强制设置为 [itemExtent]，在横轴方向上被强制设置为 [SliverConstraints.crossAxisExtent]。

[SliverFixedExtentList] 比 [SliverList] 更高效，因为它无需对子组件执行布局即可获得它们在主轴方向上的范围。

{@tool snippet}

下面这个可以插入 [CustomScrollView.slivers] 列表中的示例，展示了数量无限、颜色深浅各异的蓝色条目：

```dart
SliverFixedExtentList(
  itemExtent: 50.0,
  delegate: SliverChildBuilderDelegate(
    (BuildContext context, int index) {
      return Container(
        alignment: Alignment.center,
        color: Colors.lightBlue[100 * (index % 9)],
        child: Text('list item $index'),
      );
    },
  ),
)
```

{@end-tool}

{@macro flutter.widgets.SliverChildDelegate.lifecycle}

另请参阅：

- [SliverPrototypeExtentList]：与 [SliverFixedExtentList] 类似，但它使用一个原型列表项而非像素值来定义每一项在主轴方向上的范围。
- [SliverVariedExtentList]：支持范围各不相同（但预先已知）的子组件。
- [SliverFillViewport]：根据 [SliverConstraints.viewportMainAxisExtent] 决定 [itemExtent]。
- [SliverList]：不要求其子组件在主轴方向上具有相同的范围。

## 构造函数

### new

```dart
const SliverFixedExtentList({
  Key? key,
  required SliverChildDelegate delegate,
  required double itemExtent,
})
```

创建一个将具有相同主轴范围的盒模型子组件以线性数组方式排列的 sliver。

### builder

```dart
SliverFixedExtentList.builder({
  Key? key,
  required NullableIndexedWidgetBuilder itemBuilder,
  required double itemExtent,
  ChildIndexGetter? findChildIndexCallback,
  int? itemCount,
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  bool addSemanticIndexes = true,
  int semanticIndexOffset = 0,
})
```

一个沿主轴以线性数组方式排列多个盒模型子组件的 sliver。

[SliverFixedExtentList] 会将其子组件沿主轴以线性数组方式排列，从偏移量 0 开始且不留间隙。每个子组件在主轴方向上被强制设置为 [itemExtent]，在横轴方向上被强制设置为 [SliverConstraints.crossAxisExtent]。

该构造函数适用于子组件数量庞大（甚至无限）且其范围已经确定的 sliver 列表。

提供非空的 `itemCount` 能提升 [SliverFixedExtentList] 估算最大滚动范围的能力。

`itemBuilder` 只会以大于等于 0 且小于 `itemCount` 的索引被调用。

{@macro flutter.widgets.ListView.builder.itemBuilder}

`itemExtent` 参数是每一项的范围。

{@macro flutter.widgets.PageView.findChildIndexCallback}

`addAutomaticKeepAlives` 参数对应 [SliverChildBuilderDelegate.addAutomaticKeepAlives] 属性。`addRepaintBoundaries` 参数对应 [SliverChildBuilderDelegate.addRepaintBoundaries] 属性。`addSemanticIndexes` 参数对应 [SliverChildBuilderDelegate.addSemanticIndexes] 属性。
{@tool snippet}

下面这个可以插入 [CustomScrollView.slivers] 列表中的示例，展示了数量无限、颜色深浅各异的蓝色条目：

```dart
SliverFixedExtentList.builder(
  itemExtent: 50.0,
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
SliverFixedExtentList.list({
  Key? key,
  required List<Widget> children,
  required double itemExtent,
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  bool addSemanticIndexes = true,
})
```

一个沿主轴以线性数组方式排列多个盒模型子组件的 sliver。

[SliverFixedExtentList] 会将其子组件沿主轴以线性数组方式排列，从偏移量 0 开始且不留间隙。每个子组件在主轴方向上被强制设置为 [itemExtent]，在横轴方向上被强制设置为 [SliverConstraints.crossAxisExtent]。

该构造函数使用一个 [Widget] 列表来构建该 sliver。

`addAutomaticKeepAlives` 参数对应 [SliverChildBuilderDelegate.addAutomaticKeepAlives] 属性。`addRepaintBoundaries` 参数对应 [SliverChildBuilderDelegate.addRepaintBoundaries] 属性。`addSemanticIndexes` 参数对应 [SliverChildBuilderDelegate.addSemanticIndexes] 属性。

{@tool snippet}
下面这个可以插入 [CustomScrollView.slivers] 列表中的示例，展示了数量无限、颜色深浅各异的蓝色条目：

```dart
SliverFixedExtentList.list(
  itemExtent: 50.0,
  children: const <Widget>[
    Text('Hello'),
    Text('World!'),
  ],
);
```

{@end-tool}

## 实例属性

### itemExtent

子组件在主轴方向上被强制设置的范围。
