---
title: TwoDimensionalChildListDelegate
slug: TwoDimensionalChildListDelegate-class
---

A delegate that supplies children for a [TwoDimensionalViewport] using an explicit two dimensional array.

In general, building all the widgets in advance is not efficient. It is better to create a delegate that builds them on demand using [TwoDimensionalChildBuilderDelegate] or by subclassing [TwoDimensionalChildDelegate] directly.

This class is provided for the cases where either the list of children is known well in advance (ideally the children are themselves compile-time constants, for example), and therefore will not be built each time the delegate itself is created, or the array is small, such that it's likely always visible (and thus there is nothing to be gained by building it on demand).

The widgets in the given [children] list are automatically wrapped in [RepaintBoundary] widgets if [addRepaintBoundaries] is true (also the default).

The [children] are accessed for each [ChildVicinity.yIndex] and [ChildVicinity.xIndex] of the [TwoDimensionalViewport] as `children[vicinity.yIndex][vicinity.xIndex]`.

See also:

- [TwoDimensionalChildBuilderDelegate], which is a delegate that uses a builder callback to construct the children.
- [SliverChildBuilderDelegate], which is a delegate that uses a builder callback to construct the children in one dimension instead of two.
- [SliverChildListDelegate], which is a delegate that has an explicit list of children in one dimension instead of two.

## 构造函数

### new

```dart
TwoDimensionalChildListDelegate({
  bool addRepaintBoundaries = true,
  bool addAutomaticKeepAlives = true,
  required List<List<Widget>> children,
})
```

Creates a delegate that supplies children for a [TwoDimensionalScrollView].

The [children] and [addRepaintBoundaries] must not be null.

## 实例属性

### addAutomaticKeepAlives
{@macro flutter.widgets.SliverChildBuilderDelegate.addAutomaticKeepAlives}

### addRepaintBoundaries
{@macro flutter.widgets.SliverChildBuilderDelegate.addRepaintBoundaries}

### children
The widgets to display.

Also, a [Widget] in Flutter is immutable, so directly modifying the [children] such as `someWidget.children.add(...)` or passing a reference of the original list value to the [children] parameter will result in incorrect behaviors. Whenever the children list is modified, a new list object must be provided.

The [children] are accessed for each [ChildVicinity.yIndex] and [ChildVicinity.xIndex] of the [TwoDimensionalViewport] as `children[vicinity.yIndex][vicinity.xIndex]`.

