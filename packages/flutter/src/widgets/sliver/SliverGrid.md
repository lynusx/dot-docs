---
title: SliverGrid
slug: SliverGrid-class
---

一个将多个盒模型子组件以二维方式排列的 sliver。

_要了解关于 sliver 的更多信息，请参阅 [CustomScrollView.slivers]。_

[SliverGrid] 会将其子组件放置在由 [gridDelegate] 决定的任意位置。每个子组件都被强制设置为 [gridDelegate] 指定的大小。

网格的主轴方向就是其滚动的方向；横轴方向则是与之正交的方向。

{@youtube 560 315 https://www.youtube.com/watch?v=ORiTTaVY6mM}

{@tool snippet}

下面这个可以插入 [CustomScrollView.slivers] 列表中的示例，展示了一个由二十个盒子组成的漂亮青色网格：

```dart
SliverGrid.builder(
  gridDelegate: const SliverGridDelegateWithMaxCrossAxisExtent(
    maxCrossAxisExtent: 200.0,
    mainAxisSpacing: 10.0,
    crossAxisSpacing: 10.0,
    childAspectRatio: 4.0,
  ),
  itemCount: 20,
  itemBuilder: (BuildContext context, int index) {
    return Container(
      alignment: Alignment.center,
      color: Colors.teal[100 * (index % 9)],
      child: Text('grid item $index'),
    );
  },
)
```

{@end-tool}

{@macro flutter.widgets.SliverChildDelegate.lifecycle}

另请参阅：

- [SliverList]：以线性数组方式排列其子组件。
- [SliverFixedExtentList]：以在主轴方向上范围固定的线性数组方式排列其子组件。
- [SliverPrototypeExtentList]：与 [SliverFixedExtentList] 类似，但它使用一个原型列表项而非像素值来定义每一项在主轴方向上的范围。

## 构造函数

### new

```dart
const SliverGrid({
  Key? key,
  required SliverChildDelegate delegate,
  required SliverGridDelegate gridDelegate,
})
```

创建一个将多个盒模型子组件以二维方式排列的 sliver。

### builder

```dart
SliverGrid.builder({
  Key? key,
  required SliverGridDelegate gridDelegate,
  required NullableIndexedWidgetBuilder itemBuilder,
  ChildIndexGetter? findChildIndexCallback,
  int? itemCount,
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  bool addSemanticIndexes = true,
  int semanticIndexOffset = 0,
})
```

一个创建按需生成的二维组件数组的 sliver。

该构造函数适用于子组件数量庞大（甚至无限）的 sliver 网格，因为构建器只会在子组件实际可见时才会被调用。

提供非空的 `itemCount` 能提升 [SliverGrid] 估算最大滚动范围的能力。

`itemBuilder` 只会以大于等于 0 且小于 `itemCount` 的索引被调用。

{@macro flutter.widgets.ListView.builder.itemBuilder}

{@macro flutter.widgets.PageView.findChildIndexCallback}

[gridDelegate] 参数是必需的。

`addAutomaticKeepAlives` 参数对应 [SliverChildBuilderDelegate.addAutomaticKeepAlives] 属性。`addRepaintBoundaries` 参数对应 [SliverChildBuilderDelegate.addRepaintBoundaries] 属性。`addSemanticIndexes` 参数对应 [SliverChildBuilderDelegate.addSemanticIndexes] 属性。

### count

```dart
SliverGrid.count({
  Key? key,
  required int crossAxisCount,
  double mainAxisSpacing = 0.0,
  double crossAxisSpacing = 0.0,
  double childAspectRatio = 1.0,
  List<Widget> children = const <Widget>[],
})
```

创建一个将多个盒模型子组件以二维方式排列、且横轴方向上图块数量固定的 sliver。

使用 [SliverGridDelegateWithFixedCrossAxisCount] 作为 [gridDelegate]，使用 [SliverChildListDelegate] 作为 [delegate]。

另请参阅：

- [GridView.count]：[GridView] 组件对应的等效构造函数。

### extent

```dart
SliverGrid.extent({
  Key? key,
  required double maxCrossAxisExtent,
  double mainAxisSpacing = 0.0,
  double crossAxisSpacing = 0.0,
  double childAspectRatio = 1.0,
  List<Widget> children = const <Widget>[],
})
```

创建一个将多个盒模型子组件以二维方式排列、且各图块横轴范围均有上限的 sliver。

使用 [SliverGridDelegateWithMaxCrossAxisExtent] 作为 [gridDelegate]，使用 [SliverChildListDelegate] 作为 [delegate]。

另请参阅：

- [GridView.extent]：[GridView] 组件对应的等效构造函数。

### list

```dart
SliverGrid.list({
  Key? key,
  required SliverGridDelegate gridDelegate,
  required List<Widget> children,
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  bool addSemanticIndexes = true,
  int semanticIndexOffset = 0,
})
```

创建一个将多个盒模型子组件以二维方式排列的 sliver。

_要了解关于 sliver 的更多信息，请参阅 [CustomScrollView.slivers]。_

使用 [SliverChildListDelegate] 作为 [delegate]。

`addAutomaticKeepAlives` 参数对应 [SliverChildListDelegate.addAutomaticKeepAlives] 属性。`addRepaintBoundaries` 参数对应 [SliverChildListDelegate.addRepaintBoundaries] 属性。`addSemanticIndexes` 参数对应 [SliverChildListDelegate.addSemanticIndexes] 属性。`semanticIndexOffset` 参数对应 [SliverChildListDelegate.semanticIndexOffset] 属性。

{@tool snippet}
下面这个可以插入 [CustomScrollView.slivers] 列表中的示例，展示了一个由 [Container] 组件组成的网格。

```dart
SliverGrid.list(
  gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
    crossAxisCount: 3,
  ),
  children: <Widget>[
    Container(color: Colors.red),
    Container(color: Colors.green),
    Container(color: Colors.blue),
    Container(color: Colors.yellow),
    Container(color: Colors.orange),
    Container(color: Colors.purple),
  ],
);
```

{@end-tool}

## 实例属性

### gridDelegate

控制子组件大小和位置的委托。
