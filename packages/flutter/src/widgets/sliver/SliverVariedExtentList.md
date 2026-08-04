---
title: SliverVariedExtentList
slug: SliverVariedExtentList-class
---

A sliver that places its box children in a linear array and constrains them to have the corresponding extent returned by [itemExtentBuilder].

_To learn more about slivers, see [CustomScrollView.slivers]._

[SliverVariedExtentList] arranges its children in a line along the main axis starting at offset zero and without gaps. Each child is constrained to the corresponding extent along the main axis and the [SliverConstraints.crossAxisExtent] along the cross axis.

[SliverVariedExtentList] is more efficient than [SliverList] because [SliverVariedExtentList] does not need to lay out its children to obtain their extent along the main axis. It's a little more flexible than [SliverFixedExtentList] because this allow the children to have different extents.

See also:

- [SliverFixedExtentList], whose children are forced to a given pixel extent.
- [SliverPrototypeExtentList], which is similar to [SliverFixedExtentList] except that it uses a prototype list item instead of a pixel value to define the main axis extent of each item.
- [SliverList], which does not require its children to have the same extent in the main axis.
- [SliverFillViewport], which sizes its children based on the size of the viewport, regardless of what else is in the scroll view.

## 构造函数

### new

```dart
const SliverVariedExtentList({
  Key? key,
  required SliverChildDelegate delegate,
  required ItemExtentBuilder itemExtentBuilder,
})
```

Creates a sliver that places box children with the same main axis extent in a linear array.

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

A sliver that places multiple box children in a linear array along the main axis.

[SliverVariedExtentList] places its children in a linear array along the main axis starting at offset zero and without gaps. Each child is forced to have the returned extent of [itemExtentBuilder] in the main axis and the [SliverConstraints.crossAxisExtent] in the cross axis.

This constructor is appropriate for sliver lists with a large (or infinite) number of children whose extent is already determined.

Providing a non-null `itemCount` improves the ability of the [SliverVariedExtentList] to estimate the maximum scroll extent.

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

A sliver that places multiple box children in a linear array along the main axis.

[SliverVariedExtentList] places its children in a linear array along the main axis starting at offset zero and without gaps. Each child is forced to have the returned extent of [itemExtentBuilder] in the main axis and the [SliverConstraints.crossAxisExtent] in the cross axis.

This constructor uses a list of [Widget]s to build the sliver.

## 实例属性

### itemExtentBuilder
The children extent builder.

Should return null if asked to build an item extent with a greater index than exists.

