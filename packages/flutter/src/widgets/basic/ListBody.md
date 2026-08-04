---
title: ListBody
slug: ListBody-class
---

A widget that arranges its children sequentially along a given axis, forcing them to the dimension of the parent in the other axis.

This widget is rarely used directly. Instead, consider using [ListView], which combines a similar layout algorithm with scrolling behavior, or [Column], which gives you more flexible control over the layout of a vertical set of boxes.

See also:

- [RenderListBody], which implements this layout algorithm and the documentation for which describes some of its subtleties.
- [SingleChildScrollView], which is sometimes used with [ListBody] to make the contents scrollable.
- [Column] and [Row], which implement a more elaborate version of this layout algorithm (at the cost of being slightly less efficient).
- [ListView], which implements an efficient scrolling version of this layout algorithm.
- The [catalog of layout widgets](https://flutter.dev/widgets/layout/).

## 构造函数

### new

```dart
const ListBody({
  Key? key,
  Axis mainAxis = Axis.vertical,
  bool reverse = false,
  List<Widget> children,
})
```

Creates a layout widget that arranges its children sequentially along a given axis.

By default, the [mainAxis] is [Axis.vertical].

## 实例属性

### mainAxis
The direction to use as the main axis.

### reverse
Whether the list body positions children in the reading direction.

For example, if the reading direction is left-to-right and [mainAxis] is [Axis.horizontal], then the list body positions children from left to right when [reverse] is false and from right to left when [reverse] is true.

Similarly, if [mainAxis] is [Axis.vertical], then the list body positions from top to bottom when [reverse] is false and from bottom to top when [reverse] is true.

Defaults to false.

