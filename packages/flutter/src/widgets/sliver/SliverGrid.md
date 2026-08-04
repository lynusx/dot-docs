---
title: SliverGrid
slug: SliverGrid-class
---

A sliver that places multiple box children in a two dimensional arrangement.

_To learn more about slivers, see [CustomScrollView.slivers]._

[SliverGrid] places its children in arbitrary positions determined by [gridDelegate]. Each child is forced to have the size specified by the [gridDelegate].

The main axis direction of a grid is the direction in which it scrolls; the cross axis direction is the orthogonal direction.

{@youtube 560 315 https://www.youtube.com/watch?v=ORiTTaVY6mM}

{@tool snippet}

This example, which would be inserted into a [CustomScrollView.slivers] list, shows twenty boxes in a pretty teal grid:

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

See also:

- [SliverList], which places its children in a linear array.
- [SliverFixedExtentList], which places its children in a linear array with a fixed extent in the main axis.
- [SliverPrototypeExtentList], which is similar to [SliverFixedExtentList] except that it uses a prototype list item instead of a pixel value to define the main axis extent of each item.

## 构造函数

### new

```dart
const SliverGrid({
  Key? key,
  required SliverChildDelegate delegate,
  required SliverGridDelegate gridDelegate,
})
```

Creates a sliver that places multiple box children in a two dimensional arrangement.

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

A sliver that creates a 2D array of widgets that are created on demand.

This constructor is appropriate for sliver grids with a large (or infinite) number of children because the builder is called only for those children that are actually visible.

Providing a non-null `itemCount` improves the ability of the [SliverGrid] to estimate the maximum scroll extent.

`itemBuilder` will be called only with indices greater than or equal to zero and less than `itemCount`.

{@macro flutter.widgets.ListView.builder.itemBuilder}

{@macro flutter.widgets.PageView.findChildIndexCallback}

The [gridDelegate] argument is required.

The `addAutomaticKeepAlives` argument corresponds to the [SliverChildBuilderDelegate.addAutomaticKeepAlives] property. The `addRepaintBoundaries` argument corresponds to the [SliverChildBuilderDelegate.addRepaintBoundaries] property. The `addSemanticIndexes` argument corresponds to the [SliverChildBuilderDelegate.addSemanticIndexes] property.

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

Creates a sliver that places multiple box children in a two dimensional arrangement with a fixed number of tiles in the cross axis.

Uses a [SliverGridDelegateWithFixedCrossAxisCount] as the [gridDelegate], and a [SliverChildListDelegate] as the [delegate].

See also:

- [GridView.count], the equivalent constructor for [GridView] widgets.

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

Creates a sliver that places multiple box children in a two dimensional arrangement with tiles that each have a maximum cross-axis extent.

Uses a [SliverGridDelegateWithMaxCrossAxisExtent] as the [gridDelegate], and a [SliverChildListDelegate] as the [delegate].

See also:

- [GridView.extent], the equivalent constructor for [GridView] widgets.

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

Creates a sliver that places multiple box children in a two dimensional arrangement.

_To learn more about slivers, see [CustomScrollView.slivers]._

Uses a [SliverChildListDelegate] as the [delegate].

The `addAutomaticKeepAlives` argument corresponds to the [SliverChildListDelegate.addAutomaticKeepAlives] property. The `addRepaintBoundaries` argument corresponds to the [SliverChildListDelegate.addRepaintBoundaries] property. The `addSemanticIndexes` argument corresponds to the [SliverChildListDelegate.addSemanticIndexes] property. The `semanticIndexOffset` argument corresponds to the [SliverChildListDelegate.semanticIndexOffset] property.

{@tool snippet}
This example, which would be inserted into a [CustomScrollView.slivers] list, shows a grid of [Container] widgets.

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
The delegate that controls the size and position of the children.

