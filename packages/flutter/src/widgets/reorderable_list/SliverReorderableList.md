---
title: SliverReorderableList
slug: SliverReorderableList-class
---

A sliver list that allows the user to interactively reorder the list items.

It is up to the application to wrap each child (or an internal part of the child) with a drag listener that will recognize the start of an item drag and then start the reorder by calling [SliverReorderableListState.startItemDragReorder]. This is most easily achieved by wrapping each child in a [ReorderableDragStartListener] or a [ReorderableDelayedDragStartListener]. These will take care of recognizing the start of a drag gesture and call the list state's start item drag method.

This widget's [SliverReorderableListState] can be used to manually start an item reorder, or cancel a current drag that's already underway. To refer to the [SliverReorderableListState] either provide a [GlobalKey] or use the static [SliverReorderableList.of] method from an item's build method.

See also:

- [ReorderableList], a regular widget list that allows the user to reorder its items.
- [ReorderableListView], a Material Design list that allows the user to reorder its items.

## 构造函数

### new

```dart
const SliverReorderableList({
  Key? key,
  required IndexedWidgetBuilder itemBuilder,
  ChildIndexGetter? findChildIndexCallback,
  required int itemCount,
  ReorderCallback? onReorder,
  ReorderCallback? onReorderItem,
  void Function(int)? onReorderStart,
  void Function(int)? onReorderEnd,
  double? itemExtent,
  ItemExtentBuilder? itemExtentBuilder,
  Widget? prototypeItem,
  ReorderItemProxyDecorator? proxyDecorator,
  ReorderDragBoundaryProvider? dragBoundaryProvider,
  double? autoScrollerVelocityScalar,
})
```

Creates a sliver list that allows the user to interactively reorder its items.

The [itemCount] must be greater than or equal to zero.

## 静态方法

### maybeOf

```dart
SliverReorderableListState? maybeOf(BuildContext context)
```

The state from the closest instance of this class that encloses the given context.

This method is typically used by [SliverReorderableList] item widgets that insert or remove items in response to user input.

If no [SliverReorderableList] surrounds the context given, this function will return null.

This method can be expensive (it walks the element tree).

See also:

- [of], a similar function that will throw if no [SliverReorderableList] ancestor is found.

### of

```dart
SliverReorderableListState of(BuildContext context)
```

The state from the closest instance of this class that encloses the given context.

This method is typically used by [SliverReorderableList] item widgets to start or cancel an item drag operation.

If no [SliverReorderableList] surrounds the context given, this function will assert in debug mode and throw an exception in release mode.

This method can be expensive (it walks the element tree).

See also:

- [maybeOf], a similar function that will return null if no [SliverReorderableList] ancestor is found.

## 实例属性

### autoScrollerVelocityScalar
{@macro flutter.widgets.EdgeDraggingAutoScroller.velocityScalar}

{@template flutter.widgets.SliverReorderableList.autoScrollerVelocityScalar.default}
Defaults to 50 if not set or set to null.
{@endtemplate}

### dragBoundaryProvider
{@macro flutter.widgets.reorderable_list.dragBoundaryProvider}

### findChildIndexCallback
{@macro flutter.widgets.SliverChildBuilderDelegate.findChildIndexCallback}

### itemBuilder
{@macro flutter.widgets.reorderable_list.itemBuilder}

### itemCount
{@macro flutter.widgets.reorderable_list.itemCount}

### itemExtent
{@macro flutter.widgets.list_view.itemExtent}

### itemExtentBuilder
{@macro flutter.widgets.list_view.itemExtentBuilder}

### onReorder
{@macro flutter.widgets.reorderable_list.onReorder}

### onReorderEnd
{@macro flutter.widgets.reorderable_list.onReorderEnd}

### onReorderItem
{@macro flutter.widgets.reorderable_list.onReorderItem}

### onReorderStart
{@macro flutter.widgets.reorderable_list.onReorderStart}

### prototypeItem
{@macro flutter.widgets.list_view.prototypeItem}

### proxyDecorator
{@macro flutter.widgets.reorderable_list.proxyDecorator}

