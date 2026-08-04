---
title: SliverList
slug: SliverList-class
---

A sliver that places multiple box children in a linear array along the main axis.

_To learn more about slivers, see [CustomScrollView.slivers]._

Each child is forced to have the [SliverConstraints.crossAxisExtent] in the cross axis but determines its own main axis extent.

[SliverList] determines its scroll offset by "dead reckoning" because children outside the visible part of the sliver are not materialized, which means [SliverList] cannot learn their main axis extent. Instead, newly materialized children are placed adjacent to existing children.

{@youtube 560 315 https://www.youtube.com/watch?v=ORiTTaVY6mM}

If the children have a fixed extent in the main axis, consider using [SliverFixedExtentList] rather than [SliverList] because [SliverFixedExtentList] does not need to perform layout on its children to obtain their extent in the main axis and is therefore more efficient.

{@macro flutter.widgets.SliverChildDelegate.lifecycle}

{@tool dartpad}

This example shows a [SliverList] with a dynamic number of items.

** See code in examples/api/lib/widgets/sliver/sliver_list.0.dart **
{@end-tool}

See also:

- <https://docs.flutter.dev/ui/layout/scrolling/slivers>, a description of what slivers are and how to use them.
- [CustomScrollView], which accepts slivers like [SliverList] to create custom scroll effects.
- [SliverFixedExtentList], which is more efficient for children with the same extent in the main axis.
- [SliverPrototypeExtentList], which is similar to [SliverFixedExtentList] except that it uses a prototype list item instead of a pixel value to define the main axis extent of each item.
- [SliverAnimatedList], which animates items added to or removed from a list.
- [SliverGrid], which places multiple children in a two dimensional grid.
- [SliverAnimatedGrid], a sliver which animates items when they are inserted into or removed from a grid.

## 构造函数

### new

```dart
const SliverList({Key? key, required SliverChildDelegate delegate})
```

Creates a sliver that places box children in a linear array.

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

A sliver that places multiple box children in a linear array along the main axis.

This constructor is appropriate for sliver lists with a large (or infinite) number of children because the builder is called only for those children that are actually visible.

Providing a non-null `itemCount` improves the ability of the [SliverList] to estimate the maximum scroll extent.

`itemBuilder` will be called only with indices greater than or equal to zero and less than `itemCount`.

{@macro flutter.widgets.ListView.builder.itemBuilder}

{@macro flutter.widgets.PageView.findChildIndexCallback}

The `addAutomaticKeepAlives` argument corresponds to the [SliverChildBuilderDelegate.addAutomaticKeepAlives] property. The `addRepaintBoundaries` argument corresponds to the [SliverChildBuilderDelegate.addRepaintBoundaries] property. The `addSemanticIndexes` argument corresponds to the [SliverChildBuilderDelegate.addSemanticIndexes] property.

{@tool snippet}
This example, which would be provided in [CustomScrollView.slivers], shows an infinite number of items in varying shades of blue:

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

A sliver that places multiple box children in a linear array along the main axis.

This constructor uses a list of [Widget]s to build the sliver.

The `addAutomaticKeepAlives` argument corresponds to the [SliverChildBuilderDelegate.addAutomaticKeepAlives] property. The `addRepaintBoundaries` argument corresponds to the [SliverChildBuilderDelegate.addRepaintBoundaries] property. The `addSemanticIndexes` argument corresponds to the [SliverChildBuilderDelegate.addSemanticIndexes] property.

{@tool snippet}
This example, which would be provided in [CustomScrollView.slivers], shows a list containing two [Text] widgets:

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

A sliver that places multiple box children, separated by box widgets, in a linear array along the main axis.

This constructor is appropriate for sliver lists with a large (or infinite) number of children because the builder is called only for those children that are actually visible.

Providing a non-null `itemCount` improves the ability of the [SliverList] to estimate the maximum scroll extent.

`itemBuilder` will be called only with indices greater than or equal to zero and less than `itemCount`.

{@macro flutter.widgets.ListView.builder.itemBuilder}

{@macro flutter.widgets.PageView.findChildIndexCallback}

{@macro flutter.widgets.ListView.separated.findItemIndexCallback}

The `separatorBuilder` is similar to `itemBuilder`, except it is the widget that gets placed between itemBuilder(context, index) and itemBuilder(context, index + 1).

The `addAutomaticKeepAlives` argument corresponds to the [SliverChildBuilderDelegate.addAutomaticKeepAlives] property. The `addRepaintBoundaries` argument corresponds to the [SliverChildBuilderDelegate.addRepaintBoundaries] property. The `addSemanticIndexes` argument corresponds to the [SliverChildBuilderDelegate.addSemanticIndexes] property.

{@tool snippet}
This example shows how to create a [SliverList] whose [Container] items are separated by [Divider]s. The [SliverList] would be provided in [CustomScrollView.slivers].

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

