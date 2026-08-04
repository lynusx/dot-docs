---
title: ReorderableList
slug: ReorderableList-class
---

A scrolling container that allows the user to interactively reorder the list items.

This widget is similar to one created by [ListView.builder], and uses an [IndexedWidgetBuilder] to create each item.

It is up to the application to wrap each child (or an internal part of the child such as a drag handle) with a drag listener that will recognize the start of an item drag and then start the reorder by calling [ReorderableListState.startItemDragReorder]. This is most easily achieved by wrapping each child in a [ReorderableDragStartListener] or a [ReorderableDelayedDragStartListener]. These will take care of recognizing the start of a drag gesture and call the list state's [ReorderableListState.startItemDragReorder] method.

This widget's [ReorderableListState] can be used to manually start an item reorder, or cancel a current drag. To refer to the [ReorderableListState] either provide a [GlobalKey] or use the static [ReorderableList.of] method from an item's build method.

See also:

- [SliverReorderableList], a sliver list that allows the user to reorder its items.
- [ReorderableListView], a Material Design list that allows the user to reorder its items.

## 构造函数

### new

```dart
const ReorderableList({
  Key? key,
  required IndexedWidgetBuilder itemBuilder,
  required int itemCount,
  ReorderCallback? onReorder,
  ReorderCallback? onReorderItem,
  void Function(int index)? onReorderStart,
  void Function(int index)? onReorderEnd,
  double? itemExtent,
  ItemExtentBuilder? itemExtentBuilder,
  Widget? prototypeItem,
  ReorderItemProxyDecorator? proxyDecorator,
  EdgeInsetsGeometry? padding,
  Axis scrollDirection = Axis.vertical,
  bool reverse = false,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  bool shrinkWrap = false,
  double anchor = 0.0,
  double? cacheExtent,
  ScrollCacheExtent? scrollCacheExtent,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  ScrollViewKeyboardDismissBehavior? keyboardDismissBehavior,
  String? restorationId,
  Clip clipBehavior = Clip.hardEdge,
  double? autoScrollerVelocityScalar,
  ReorderDragBoundaryProvider? dragBoundaryProvider,
})
```

Creates a scrolling container that allows the user to interactively reorder the list items.

The [itemCount] must be greater than or equal to zero.

## 静态方法

### maybeOf

```dart
ReorderableListState? maybeOf(BuildContext context)
```

The state from the closest instance of this class that encloses the given context.

This method is typically used by [ReorderableList] item widgets that insert or remove items in response to user input.

If no [ReorderableList] surrounds the context given, then this function will return null.

This method can be expensive (it walks the element tree).

See also:

- [of], a similar function that will throw if no [ReorderableList] ancestor is found.

### of

```dart
ReorderableListState of(BuildContext context)
```

The state from the closest instance of this class that encloses the given context.

This method is typically used by [ReorderableList] item widgets that insert or remove items in response to user input.

If no [ReorderableList] surrounds the given context, then this function will assert in debug mode and throw an exception in release mode.

This method can be expensive (it walks the element tree).

See also:

- [maybeOf], a similar function that will return null if no [ReorderableList] ancestor is found.

## 实例属性

### anchor
{@macro flutter.widgets.scroll_view.anchor}

### autoScrollerVelocityScalar
{@macro flutter.widgets.EdgeDraggingAutoScroller.velocityScalar}

{@macro flutter.widgets.SliverReorderableList.autoScrollerVelocityScalar.default}

### cacheExtent
{@macro flutter.rendering.RenderViewportBase.cacheExtent}

### clipBehavior
{@macro flutter.material.Material.clipBehavior}

Defaults to [Clip.hardEdge].

### controller
{@macro flutter.widgets.scroll_view.controller}

### dragBoundaryProvider
{@template flutter.widgets.reorderable_list.dragBoundaryProvider}
A callback used to provide drag boundaries during drag-and-drop reordering.

If null, the delegate returned by `DragBoundary.forRectMaybeOf` will be used. Defaults to null.
{@endtemplate}

### dragStartBehavior
{@macro flutter.widgets.scrollable.dragStartBehavior}

### itemBuilder
{@template flutter.widgets.reorderable_list.itemBuilder}
Called, as needed, to build list item widgets.

List items are only built when they're scrolled into view.

The [IndexedWidgetBuilder] index parameter indicates the item's position in the list. The value of the index parameter will be between zero and one less than [itemCount]. All items in the list must have a unique [Key], and should have some kind of listener to start the drag (usually a [ReorderableDragStartListener] or [ReorderableDelayedDragStartListener]).
{@endtemplate}

### itemCount
{@template flutter.widgets.reorderable_list.itemCount}
The number of items in the list.

It must be a non-negative integer. When zero, nothing is displayed and the widget occupies no space.
{@endtemplate}

### itemExtent
{@macro flutter.widgets.list_view.itemExtent}

### itemExtentBuilder
{@macro flutter.widgets.list_view.itemExtentBuilder}

### keyboardDismissBehavior
{@macro flutter.widgets.scroll_view.keyboardDismissBehavior}

If [keyboardDismissBehavior] is null then it will fallback to the inherited [ScrollBehavior.getKeyboardDismissBehavior].

### onReorder
{@template flutter.widgets.reorderable_list.onReorder}
A callback used by the list to report that a list item has been dragged to a new location in the list and the application should update the order of the items.

If `oldIndex` is before `newIndex`, removing the item at `oldIndex` from the list will reduce the list's length by one. Implementations will need to account for this when inserting before `newIndex`.

This callback has been deprecated in favor of [onReorderItem], which simplifies the reordering logic by automatically handling index adjustments. To migrate, remove the manual adjustment of `newIndex` when items are moved downward in the list.

For example:

```dart
onReorder: (int oldIndex, int newIndex) {
  if (newIndex > oldIndex) {
    newIndex -= 1;
  }

  // Handle reordering...
}
```

becomes

```dart
onReorderItem: (int oldIndex, int newIndex) {
  // Handle reordering...
}
```
{@endtemplate}

### onReorderEnd
{@template flutter.widgets.reorderable_list.onReorderEnd}
A callback that is called when the dragged item is dropped.

The index parameter of the callback is the index where the item is dropped. Unlike [onReorderItem], this is called even when the list item is dropped in the same location.

See also:

- [onReorderStart], which is a called when an item drag has started.
- [onReorderItem], which reports that a list item has been dragged to a new location.
{@endtemplate}

### onReorderItem
{@template flutter.widgets.reorderable_list.onReorderItem}
A callback used by the list to report that a list item has been dragged to a new location in the list and the application should update the order of the items.
{@endtemplate}

### onReorderStart
{@template flutter.widgets.reorderable_list.onReorderStart}
A callback that is called when an item drag has started.

The index parameter of the callback is the index of the selected item.

See also:

- [onReorderEnd], which is a called when the dragged item is dropped.
- [onReorderItem], which reports that a list item has been dragged to a new location.
{@endtemplate}

### padding
{@template flutter.widgets.reorderable_list.padding}
The amount of space by which to inset the list contents.

It defaults to `EdgeInsets.all(0)`.
{@endtemplate}

### physics
{@macro flutter.widgets.scroll_view.physics}

### primary
{@macro flutter.widgets.scroll_view.primary}

### prototypeItem
{@macro flutter.widgets.list_view.prototypeItem}

### proxyDecorator
{@template flutter.widgets.reorderable_list.proxyDecorator}
A callback that allows the app to add an animated decoration around an item when it is being dragged.
{@endtemplate}

### restorationId
{@macro flutter.widgets.scrollable.restorationId}

### reverse
{@macro flutter.widgets.scroll_view.reverse}

### scrollCacheExtent
{@macro flutter.rendering.RenderViewportBase.scrollCacheExtent}

### scrollDirection
{@macro flutter.widgets.scroll_view.scrollDirection}

### shrinkWrap
{@macro flutter.widgets.scroll_view.shrinkWrap}

