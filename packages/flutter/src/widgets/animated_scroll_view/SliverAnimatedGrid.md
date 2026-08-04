---
title: SliverAnimatedGrid
slug: SliverAnimatedGrid-class
---

A [SliverGrid] that animates items when they are inserted or removed.

This widget's [SliverAnimatedGridState] can be used to dynamically insert or remove items. To refer to the [SliverAnimatedGridState] either provide a [GlobalKey] or use the static [SliverAnimatedGrid.of] method from an item's input callback.

{@tool dartpad}
This sample application uses a [SliverAnimatedGrid] to create an animated effect when items are removed or added to the grid.

** See code in examples/api/lib/widgets/animated_grid/sliver_animated_grid.0.dart **
{@end-tool}

See also:

- [AnimatedGrid], a non-sliver scrolling container that animates items when they are inserted into or removed from a grid.
- [SliverGrid], which does not animate items when they are inserted or removed from a grid.
- [SliverList], which displays a non-animated list of items.
- [SliverAnimatedList], which animates items added and removed from a list instead of a grid.

## 构造函数

### new

```dart
const SliverAnimatedGrid({
  Key? key,
  required AnimatedItemBuilder itemBuilder,
  required SliverGridDelegate gridDelegate,
  ChildIndexGetter? findChildIndexCallback,
  int initialItemCount = 0,
})
```

Creates a [SliverGrid] that animates items when they are inserted or removed.

## 静态方法

### maybeOf

```dart
SliverAnimatedGridState? maybeOf(BuildContext context)
```

The state from the closest instance of this class that encloses the given context.

This method is typically used by [SliverAnimatedGrid] item widgets that insert or remove items in response to user input.

If no [SliverAnimatedGrid] surrounds the context given, then this function will return null.

This method can be expensive (it walks the element tree).

See also:

- [of], a similar function that will throw if no [SliverAnimatedGrid] ancestor is found.

### of

```dart
SliverAnimatedGridState of(BuildContext context)
```

The state from the closest instance of this class that encloses the given context.

This method is typically used by [SliverAnimatedGrid] item widgets that insert or remove items in response to user input.

If no [SliverAnimatedGrid] surrounds the context given, then this function will assert in debug mode and throw an exception in release mode.

This method can be expensive (it walks the element tree).

See also:

- [maybeOf], a similar function that will return null if no [SliverAnimatedGrid] ancestor is found.

## 实例属性

### gridDelegate
{@macro flutter.widgets.AnimatedGrid.gridDelegate}

