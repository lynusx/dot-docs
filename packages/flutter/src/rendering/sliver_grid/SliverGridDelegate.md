---
title: SliverGridDelegate
slug: SliverGridDelegate-class
---

Controls the layout of tiles in a grid.

Given the current constraints on the grid, a [SliverGridDelegate] computes the layout for the tiles in the grid. The tiles can be placed arbitrarily, but it is more efficient to place tiles roughly in order by scroll offset because grids reify a contiguous sequence of children.

{@tool dartpad}
This example shows how a [SliverGridDelegate] returns a [SliverGridLayout] configured based on the provided [SliverConstraints] in [getLayout].

** See code in examples/api/lib/widgets/scroll_view/grid_view.0.dart **
{@end-tool}

See also:

- [SliverGridDelegateWithFixedCrossAxisCount], which creates a layout with a fixed number of tiles in the cross axis.
- [SliverGridDelegateWithMaxCrossAxisExtent], which creates a layout with tiles that have a maximum cross-axis extent.
- [GridView], which uses this delegate to control the layout of its tiles.
- [SliverGrid], which uses this delegate to control the layout of its tiles.
- [RenderSliverGrid], which uses this delegate to control the layout of its tiles.

## 构造函数

### new

```dart
const SliverGridDelegate()
```

Abstract const constructor. This constructor enables subclasses to provide const constructors so that they can be used in const expressions.

## 实例方法

### getLayout

```dart
SliverGridLayout getLayout(SliverConstraints constraints)
```

Returns information about the size and position of the tiles in the grid.

### shouldRelayout

```dart
bool shouldRelayout(covariant SliverGridDelegate oldDelegate)
```

Override this method to return true when the children need to be laid out.

This should compare the fields of the current delegate and the given `oldDelegate` and return true if the fields are such that the layout would be different.

