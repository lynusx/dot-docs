---
title: TwoDimensionalChildBuilderDelegate
slug: TwoDimensionalChildBuilderDelegate-class
---

A delegate that supplies children for a [TwoDimensionalScrollView] using a builder callback.

The widgets returned from the builder callback are automatically wrapped in [RepaintBoundary] widgets if [addRepaintBoundaries] is true (also the default).

See also:

- [TwoDimensionalChildListDelegate], which is a similar delegate that has an explicit two dimensional array of children.
- [SliverChildBuilderDelegate], which is a delegate that uses a builder callback to construct the children in one dimension instead of two.
- [SliverChildListDelegate], which is a delegate that has an explicit list of children in one dimension instead of two.

## 构造函数

### new

```dart
TwoDimensionalChildBuilderDelegate({
  required TwoDimensionalIndexedWidgetBuilder builder,
  int? maxXIndex,
  int? maxYIndex,
  bool addRepaintBoundaries = true,
  bool addAutomaticKeepAlives = true,
})
```

Creates a delegate that supplies children for a [TwoDimensionalScrollView] using the given builder callback.

## 实例属性

### addAutomaticKeepAlives
{@macro flutter.widgets.SliverChildBuilderDelegate.addAutomaticKeepAlives}

### addRepaintBoundaries
{@macro flutter.widgets.SliverChildBuilderDelegate.addRepaintBoundaries}

### builder
Called to build children on demand.

Implementors of [RenderTwoDimensionalViewport.layoutChildSequence] call this builder to create the children of the viewport. For [ChildVicinity] indices greater than [maxXIndex] or [maxYIndex], null will be returned by the default [build] implementation. This default behavior can be changed by overriding the build method.

Must return null if asked to build a widget with a [ChildVicinity] that does not exist.

The delegate wraps the children returned by this builder in [RepaintBoundary] widgets if [addRepaintBoundaries] is true.

### maxXIndex
no setter
The maximum [ChildVicinity.xIndex] for children in the x axis.

{@template flutter.widgets.twoDimensionalChildBuilderDelegate.maxIndex}
For each [ChildVicinity], the child's relative location is described in terms of x and y indices to facilitate a consistent visitor pattern for all children in the viewport.

This is fairly straightforward in the context of a table implementation, where there is usually the same number of columns in every row and vice versa, each aligned one after the other.

When plotting children more abstractly in two dimensional space, there may be more x indices for a given y index than another y index. An example of this would be a scatter plot where there are more children at the top of the graph than at the bottom.

If null, subclasses of [RenderTwoDimensionalViewport] can continue call on the [builder] until null has been returned for each known index of x and y. In some cases, null may not be a terminating result, such as a table with a merged cell spanning multiple indices. Refer to the [TwoDimensionalViewport] subclass to learn how this value is applied in the specific use case.

If not null, the value must be greater than or equal to -1, where -1 indicates there will be no children at all provided to the [TwoDimensionalViewport].

If the value changes, the delegate will call [notifyListeners]. This informs the [RenderTwoDimensionalViewport] that any cached information from the delegate is invalid.
{@endtemplate}

This value represents the greatest x index of all [ChildVicinity]s for the two dimensional scroll view.

See also:

- [RenderTwoDimensionalViewport.buildOrObtainChildFor], the method that leads to calling on the delegate to build a child of the given [ChildVicinity].

### maxYIndex
no setter
The maximum [ChildVicinity.yIndex] for children in the y axis.

{@macro flutter.widgets.twoDimensionalChildBuilderDelegate.maxIndex}

This value represents the greatest y index of all [ChildVicinity]s for the two dimensional scroll view.

See also:

- [RenderTwoDimensionalViewport.buildOrObtainChildFor], the method that leads to calling on the delegate to build a child of the given [ChildVicinity].

