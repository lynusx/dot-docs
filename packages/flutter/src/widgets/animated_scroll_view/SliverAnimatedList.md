---
title: SliverAnimatedList
slug: SliverAnimatedList-class
---

A [SliverList] that animates items when they are inserted or removed.

This widget's [SliverAnimatedListState] can be used to dynamically insert or remove items. To refer to the [SliverAnimatedListState] either provide a [GlobalKey] or use the static [SliverAnimatedList.of] method from a list item's input callback.

{@tool dartpad}
This sample application uses a [SliverAnimatedList] to create an animated effect when items are removed or added to the list.

** See code in examples/api/lib/widgets/animated_list/sliver_animated_list.0.dart **
{@end-tool}

See also:

- [SliverList], which does not animate items when they are inserted or removed.
- [AnimatedList], a non-sliver scrolling container that animates items when they are inserted or removed.
- [SliverAnimatedGrid], a sliver which animates items when they are inserted into or removed from a grid.
- [AnimatedGrid], a non-sliver scrolling container that animates items when they are inserted into or removed from a grid.

## 构造函数

### new

```dart
const SliverAnimatedList({
  Key? key,
  required AnimatedItemBuilder itemBuilder,
  ChildIndexGetter? findChildIndexCallback,
  int initialItemCount = 0,
})
```

Creates a [SliverList] that animates items when they are inserted or removed.

## 静态方法

### maybeOf

```dart
SliverAnimatedListState? maybeOf(BuildContext context)
```

The [SliverAnimatedListState] from the closest instance of this class that encloses the given context.

This method is typically used by [SliverAnimatedList] item widgets that insert or remove items in response to user input.

If no [SliverAnimatedList] surrounds the context given, then this function will return null.

This method can be expensive (it walks the element tree).

This method does not create a dependency, and so will not cause rebuilding when the state changes.

See also:

- [of], a similar function that will throw if no [SliverAnimatedList] ancestor is found.

### of

```dart
SliverAnimatedListState of(BuildContext context)
```

The [SliverAnimatedListState] from the closest instance of this class that encloses the given context.

This method is typically used by [SliverAnimatedList] item widgets that insert or remove items in response to user input.

If no [SliverAnimatedList] surrounds the context given, then this function will assert in debug mode and throw an exception in release mode.

This method can be expensive (it walks the element tree).

This method does not create a dependency, and so will not cause rebuilding when the state changes.

See also:

- [maybeOf], a similar function that will return null if no [SliverAnimatedList] ancestor is found.

