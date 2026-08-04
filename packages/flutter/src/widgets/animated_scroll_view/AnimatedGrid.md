---
title: AnimatedGrid
slug: AnimatedGrid-class
---

A scrolling container that animates items when they are inserted into or removed from a grid. in a grid.

This widget's [AnimatedGridState] can be used to dynamically insert or remove items. To refer to the [AnimatedGridState] either provide a [GlobalKey] or use the static [of] method from an item's input callback.

This widget is similar to one created by [GridView.builder].

{@tool dartpad}
This sample application uses an [AnimatedGrid] to create an effect when items are removed or added to the grid.

** See code in examples/api/lib/widgets/animated_grid/animated_grid.0.dart **
{@end-tool}

By default, [AnimatedGrid] will automatically pad the limits of the grid's scrollable to avoid partial obstructions indicated by [MediaQuery]'s padding. To avoid this behavior, override with a zero [padding] property.

{@tool snippet}
The following example demonstrates how to override the default top and bottom padding using [MediaQuery.removePadding].

```dart
Widget myWidget(BuildContext context) {
  return MediaQuery.removePadding(
    context: context,
    removeTop: true,
    removeBottom: true,
    child: AnimatedGrid(
      gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
        crossAxisCount: 3,
      ),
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

- [SliverAnimatedGrid], a sliver which animates items when they are inserted into or removed from a grid.
- [SliverAnimatedList], a sliver which animates items added and removed from a list instead of a grid.
- [AnimatedList], which animates items added and removed from a list instead of a grid.

## 构造函数

### new

```dart
const AnimatedGrid({
  Key? key,
  required AnimatedItemBuilder itemBuilder,
  required SliverGridDelegate gridDelegate,
  int initialItemCount = 0,
  Axis scrollDirection = Axis.vertical,
  bool reverse = false,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  EdgeInsetsGeometry? padding,
  Clip clipBehavior = Clip.hardEdge,
  ScrollCacheExtent? scrollCacheExtent,
})
```

Creates a scrolling container that animates items when they are inserted or removed.

## 静态方法

### maybeOf

```dart
AnimatedGridState? maybeOf(BuildContext context)
```

The state from the closest instance of this class that encloses the given context.

This method is typically used by [AnimatedGrid] item widgets that insert or remove items in response to user input.

If no [AnimatedGrid] surrounds the context given, then this function will return null.

This method can be expensive (it walks the element tree).

This method does not create a dependency, and so will not cause rebuilding when the state changes.

See also:

- [of], a similar function that will throw if no [AnimatedGrid] ancestor is found.

### of

```dart
AnimatedGridState of(BuildContext context)
```

The state from the closest instance of this class that encloses the given context.

This method is typically used by [AnimatedGrid] item widgets that insert or remove items in response to user input.

If no [AnimatedGrid] surrounds the context given, then this function will assert in debug mode and throw an exception in release mode.

This method can be expensive (it walks the element tree).

This method does not create a dependency, and so will not cause rebuilding when the state changes.

See also:

- [maybeOf], a similar function that will return null if no [AnimatedGrid] ancestor is found.

## 实例属性

### gridDelegate
{@template flutter.widgets.AnimatedGrid.gridDelegate}
A delegate that controls the layout of the children within the [AnimatedGrid].

See also:

- [SliverGridDelegateWithFixedCrossAxisCount], which creates a layout with a fixed number of tiles in the cross axis.
- [SliverGridDelegateWithMaxCrossAxisExtent], which creates a layout with tiles that have a maximum cross-axis extent.
{@endtemplate}

