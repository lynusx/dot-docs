---
title: SliverList
slug: SliverList-class
---

一个沿主轴以线性数组方式排列多个盒模型子组件的 sliver。

_要了解关于 sliver 的更多信息，请参阅 [CustomScrollView.slivers]。_

每个子组件在横轴方向上被强制设置为 [SliverConstraints.crossAxisExtent]，但会自行决定其主轴方向上的范围。

[SliverList] 通过“航位推算”（dead reckoning）来确定其滚动偏移量，因为该 sliver 中不可见部分的子组件并未被实例化，这意味着 [SliverList] 无法得知它们在主轴方向上的范围。因此，新实例化的子组件会被放置在已有子组件的相邻位置。

{@youtube 560 315 https://www.youtube.com/watch?v=ORiTTaVY6mM}

如果子组件在主轴方向上具有固定范围，可以考虑使用 [SliverFixedExtentList] 而非 [SliverList]，因为 [SliverFixedExtentList] 无需对其子组件执行布局即可获得它们在主轴方向上的范围，因此效率更高。

{@macro flutter.widgets.SliverChildDelegate.lifecycle}

{@tool dartpad}

此示例展示了一个子项数量可动态变化的 [SliverList]。

** See code in examples/api/lib/widgets/sliver/sliver_list.0.dart **
{@end-tool}

另请参阅：

- <https://docs.flutter.dev/ui/layout/scrolling/slivers>：介绍 sliver 是什么以及如何使用它们。
- [CustomScrollView]：接受像 [SliverList] 这样的 sliver 来创建自定义滚动效果。
- [SliverFixedExtentList]：对于在主轴方向上具有相同范围的子组件，效率更高。
- [SliverPrototypeExtentList]：与 [SliverFixedExtentList] 类似，但它使用一个原型列表项而非像素值来定义每一项在主轴方向上的范围。
- [SliverAnimatedList]：为添加到列表或从列表移除的项添加动画效果。
- [SliverGrid]：将多个子组件以二维网格方式排列。
- [SliverAnimatedGrid]：一个在项被插入网格或从网格移除时添加动画效果的 sliver。

## 构造函数

### new

```dart
const SliverList({Key? key, required SliverChildDelegate delegate})
```

创建一个将盒模型子组件以线性数组方式排列的 sliver。

### builder

```dart
SliverList.builder({
  Key? key,
  required NullableIndexedWidgetBuilder itemBuilder,
  ChildIndexGetter? findChildIndexCallback,
  int? itemCount,
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  bool addSemanticIndexes = true,
  int semanticIndexOffset = 0,
})
```

一个沿主轴以线性数组方式排列多个盒模型子组件的 sliver。

该构造函数适用于子组件数量庞大（甚至无限）的 sliver 列表，因为构建器只会在子组件实际可见时才会被调用。

提供非空的 `itemCount` 能提升 [SliverList] 估算最大滚动范围的能力。

`itemBuilder` 只会以大于等于 0 且小于 `itemCount` 的索引被调用。

{@macro flutter.widgets.ListView.builder.itemBuilder}

{@macro flutter.widgets.PageView.findChildIndexCallback}

`addAutomaticKeepAlives` 参数对应 [SliverChildBuilderDelegate.addAutomaticKeepAlives] 属性。`addRepaintBoundaries` 参数对应 [SliverChildBuilderDelegate.addRepaintBoundaries] 属性。`addSemanticIndexes` 参数对应 [SliverChildBuilderDelegate.addSemanticIndexes] 属性。

{@tool snippet}
下面这个可以在 [CustomScrollView.slivers] 中提供的示例，展示了数量无限、颜色深浅各异的蓝色条目：

```dart
SliverList.builder(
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
SliverList.list({
  Key? key,
  required List<Widget> children,
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  bool addSemanticIndexes = true,
})
```

一个沿主轴以线性数组方式排列多个盒模型子组件的 sliver。

该构造函数使用一个 [Widget] 列表来构建该 sliver。

`addAutomaticKeepAlives` 参数对应 [SliverChildBuilderDelegate.addAutomaticKeepAlives] 属性。`addRepaintBoundaries` 参数对应 [SliverChildBuilderDelegate.addRepaintBoundaries] 属性。`addSemanticIndexes` 参数对应 [SliverChildBuilderDelegate.addSemanticIndexes] 属性。

{@tool snippet}
下面这个可以在 [CustomScrollView.slivers] 中提供的示例，展示了一个包含两个 [Text] 组件的列表：

```dart
SliverList.list(
  children: const <Widget>[
    Text('Hello'),
    Text('World!'),
  ],
);
```

{@end-tool}

### separated

```dart
SliverList.separated({
  Key? key,
  required NullableIndexedWidgetBuilder itemBuilder,
  @Deprecated(
    'Use findItemIndexCallback instead. '
    'findChildIndexCallback returns child indices (which include separators), '
    'while findItemIndexCallback returns item indices (which do not). '
    'If you were multiplying results by 2 to account for separators, '
    'you can remove that workaround when migrating to findItemIndexCallback. '
    'This feature was deprecated after v3.37.0-1.0.pre.',
  )
  ChildIndexGetter? findChildIndexCallback,
  ChildIndexGetter? findItemIndexCallback,
  required NullableIndexedWidgetBuilder separatorBuilder,
  int? itemCount,
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  bool addSemanticIndexes = true,
})
```

一个沿主轴以线性数组方式排列多个盒模型子组件、并用盒模型组件将它们分隔开的 sliver。

该构造函数适用于子组件数量庞大（甚至无限）的 sliver 列表，因为构建器只会在子组件实际可见时才会被调用。

提供非空的 `itemCount` 能提升 [SliverList] 估算最大滚动范围的能力。

`itemBuilder` 只会以大于等于 0 且小于 `itemCount` 的索引被调用。

{@macro flutter.widgets.ListView.builder.itemBuilder}

{@macro flutter.widgets.PageView.findChildIndexCallback}

{@macro flutter.widgets.ListView.separated.findItemIndexCallback}

`separatorBuilder` 与 `itemBuilder` 类似，只是它是放置在 itemBuilder(context, index) 和 itemBuilder(context, index + 1) 之间的组件。

`addAutomaticKeepAlives` 参数对应 [SliverChildBuilderDelegate.addAutomaticKeepAlives] 属性。`addRepaintBoundaries` 参数对应 [SliverChildBuilderDelegate.addRepaintBoundaries] 属性。`addSemanticIndexes` 参数对应 [SliverChildBuilderDelegate.addSemanticIndexes] 属性。

{@tool snippet}
此示例展示了如何创建一个其 [Container] 子项由 [Divider] 分隔的 [SliverList]。该 [SliverList] 可以在 [CustomScrollView.slivers] 中提供。

```dart
SliverList.separated(
  itemBuilder: (BuildContext context, int index) {
    return Container(
      alignment: Alignment.center,
      color: Colors.lightBlue[100 * (index % 9)],
      child: Text('list item $index'),
    );
  },
  separatorBuilder: (BuildContext context, int index) {
    return const SizedBox(
      height: 1.0,
      width: double.infinity,
      child: ColoredBox(color: Color(0xFF000000)),
    );
  },
)
```

{@end-tool}
