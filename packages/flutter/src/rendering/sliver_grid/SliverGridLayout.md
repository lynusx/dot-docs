---
title: SliverGridLayout
slug: SliverGridLayout-class
---

The size and position of all the tiles in a [RenderSliverGrid].

Rather that providing a grid with a [SliverGridLayout] directly, the grid is provided a [SliverGridDelegate], which computes a [SliverGridLayout] given a set of [SliverConstraints]. This allows the algorithm to dynamically respond to changes in the environment (e.g. the user rotating the device).

The tiles can be placed arbitrarily, but it is more efficient to place tiles roughly in order by scroll offset because grids reify a contiguous sequence of children.

{@tool dartpad}
This example shows how to construct a custom [SliverGridLayout] to lay tiles in a grid form with some cells stretched to fit the entire width of the grid (sometimes called "hero tiles").

** See code in examples/api/lib/widgets/scroll_view/grid_view.0.dart **
{@end-tool}

See also:

- [SliverGridRegularTileLayout], which represents a layout that uses equally sized and spaced tiles.
- [SliverGridGeometry], which represents the size and position of a single tile in a grid.
- [SliverGridDelegate.getLayout], which returns this object to describe the delegate's layout.
- [RenderSliverGrid], which uses this class during its [RenderSliverGrid.performLayout] method.

## 构造函数

### new

```dart
const SliverGridLayout()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例方法

### computeMaxScrollOffset

```dart
double computeMaxScrollOffset(int childCount)
```

The scroll extent needed to fully display all the tiles if there are `childCount` children in total.

The child count will never be null.

### getGeometryForChildIndex

```dart
SliverGridGeometry getGeometryForChildIndex(int index)
```

The size and position of the child with the given index.

### getMaxChildIndexForScrollOffset

```dart
int getMaxChildIndexForScrollOffset(double scrollOffset)
```

The maximum child index that intersects with (or is before) this scroll offset.

### getMinChildIndexForScrollOffset

```dart
int getMinChildIndexForScrollOffset(double scrollOffset)
```

The minimum child index that intersects with (or is after) this scroll offset.

