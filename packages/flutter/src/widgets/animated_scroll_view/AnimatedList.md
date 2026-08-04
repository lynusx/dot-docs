---
title: AnimatedList
slug: AnimatedList-class
---

A scrolling container that animates items when they are inserted or removed.

This widget's [AnimatedListState] can be used to dynamically insert or remove items. To refer to the [AnimatedListState] either provide a [GlobalKey] or use the static [of] method from an item's input callback.

This widget is similar to one created by [ListView.builder].

{@youtube 560 315 https://www.youtube.com/watch?v=ZtfItHwFlZ8}

{@tool dartpad}
This sample application uses an [AnimatedList] to create an effect when items are removed or added to the list.

** See code in examples/api/lib/widgets/animated_list/animated_list.0.dart **
{@end-tool}

By default, [AnimatedList] will automatically pad the limits of the list's scrollable to avoid partial obstructions indicated by [MediaQuery]'s padding. To avoid this behavior, override with a zero [padding] property.

{@tool snippet}
The following example demonstrates how to override the default top and bottom padding using [MediaQuery.removePadding].

```dart
Widget myWidget(BuildContext context) {
  return MediaQuery.removePadding(
    context: context,
    removeTop: true,
    removeBottom: true,
    child: AnimatedList(
      initialItemCount: 50,
      itemBuilder: (BuildContext context, int index, Animation<double> animation) {
        return Card(
          color: Colors.amber,
          child: Center(child: Text('$index')),
        );
      }
    ),
  );
}
```
{@end-tool}

See also:

- [SliverAnimatedList], a sliver that animates items when they are inserted or removed from a list.
- [SliverAnimatedGrid], a sliver which animates items when they are inserted or removed from a grid.
- [AnimatedGrid], a non-sliver scrolling container that animates items when they are inserted or removed in a grid.

## 构造函数

### new

```dart
const AnimatedList({
  Key? key,
  required AnimatedItemBuilder itemBuilder,
  int initialItemCount = 0,
  Axis scrollDirection = Axis.vertical,
  bool reverse = false,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  bool shrinkWrap = false,
  EdgeInsetsGeometry? padding,
  Clip clipBehavior = Clip.hardEdge,
  ScrollCacheExtent? scrollCacheExtent,
})
```

Creates a scrolling container that animates items when they are inserted or removed.

### separated

```dart
AnimatedList.separated({
  Key? key,
  required AnimatedItemBuilder itemBuilder,
  required AnimatedItemBuilder separatorBuilder,
  required AnimatedItemBuilder? removedSeparatorBuilder,
  int initialItemCount = 0,
  Axis scrollDirection = Axis.vertical,
  bool reverse = false,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  bool shrinkWrap = false,
  EdgeInsetsGeometry? padding,
  Clip clipBehavior = Clip.hardEdge,
  ScrollCacheExtent? scrollCacheExtent,
})
```

A scrolling container that animates items with separators when they are inserted or removed.

This widget's [AnimatedListState] can be used to dynamically insert or remove items. To refer to the [AnimatedListState] either provide a [GlobalKey] or use the static [of] method from an item's input callback.

This widget is similar to one created by [ListView.separated].

{@tool dartpad}
This sample application uses an [AnimatedList.separated] to create an effect when items are removed or added to the list.

** See code in examples/api/lib/widgets/animated_list/animated_list_separated.0.dart **
{@end-tool}

By default, [AnimatedList.separated] will automatically pad the limits of the list's scrollable to avoid partial obstructions indicated by [MediaQuery]'s padding. To avoid this behavior, override with a zero [padding] property.

{@tool snippet}
The following example demonstrates how to override the default top and bottom padding using [MediaQuery.removePadding].

```dart
Widget myWidget(BuildContext context) {
  return MediaQuery.removePadding(
    context: context,
    removeTop: true,
    removeBottom: true,
    child: AnimatedList.separated(
      initialItemCount: 50,
      itemBuilder: (BuildContext context, int index, Animation<double> animation) {
        return Card(
          color: Colors.amber,
          child: Center(child: Text('$index')),
        );
      },
      separatorBuilder: (BuildContext context, int index, Animation<double> animation) {
        return const SizedBox(
          height: 1.0,
          width: double.infinity,
          child: ColoredBox(color: Color(0xFF000000)),
        );
      },
      removedSeparatorBuilder: (BuildContext context, int index, Animation<double> animation) {
        return const SizedBox(
          height: 1.0,
          width: double.infinity,
          child: ColoredBox(color: Color(0xFF000000)),
        );
      }
    ),
  );
}
```
{@end-tool}

See also:

- [SliverAnimatedList], a sliver that animates items when they are inserted or removed from a list.
- [SliverAnimatedGrid], a sliver which animates items when they are inserted or removed from a grid.
- [AnimatedGrid], a non-sliver scrolling container that animates items when they are inserted or removed in a grid.
- [AnimatedList], which animates items added and removed from a list instead of a grid.

## 静态方法

### maybeOf

```dart
AnimatedListState? maybeOf(BuildContext context)
```

The [AnimatedListState] from the closest instance of [AnimatedList] that encloses the given context.

This method is typically used by [AnimatedList] item widgets that insert or remove items in response to user input.

If no [AnimatedList] surrounds the context given, then this function will return null.

This method can be expensive (it walks the element tree).

This method does not create a dependency, and so will not cause rebuilding when the state changes.

See also:

- [of], a similar function that will throw if no [AnimatedList] ancestor is found.

### of

```dart
AnimatedListState of(BuildContext context)
```

The state from the closest instance of this class that encloses the given context.

This method is typically used by [AnimatedList] item widgets that insert or remove items in response to user input.

If no [AnimatedList] surrounds the context given, then this function will assert in debug mode and throw an exception in release mode.

This method can be expensive (it walks the element tree).

This method does not create a dependency, and so will not cause rebuilding when the state changes.

See also:

- [maybeOf], a similar function that will return null if no [AnimatedList] ancestor is found.

