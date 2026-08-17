---
title: SliverGridLayout
slug: SliverGridLayout-class
---

[RenderSliverGrid] 中所有瓦片的尺寸和位置。

网格不会被直接提供一个 [SliverGridLayout]，而是被提供一个 [SliverGridDelegate]，该委托会根据给定的一组 [SliverConstraints] 计算出 [SliverGridLayout]。这使得该算法能够动态响应环境变化（例如用户旋转设备）。

瓦片可以被放置在任意位置，但由于网格会具体化一段连续的子级序列，大致按滚动偏移量顺序放置瓦片会更高效。

{@tool dartpad}
此示例展示了如何构造一个自定义 [SliverGridLayout]，以网格形式排布瓦片，其中部分单元格会被拉伸以撑满整个网格宽度（有时称为"英雄瓦片"）。

** See code in examples/api/lib/widgets/scroll_view/grid_view.0.dart **
{@end-tool}

另请参阅：

- [SliverGridRegularTileLayout]，表示使用等尺寸、等间距瓦片的布局。
- [SliverGridGeometry]，表示网格中单个瓦片的尺寸和位置。
- [SliverGridDelegate.getLayout]，返回此对象以描述该委托的布局。
- [RenderSliverGrid]，在其 [RenderSliverGrid.performLayout] 方法中使用此类。

## 构造函数

### new

```dart
const SliverGridLayout()
```

抽象的 const 构造函数。此构造函数使子类能够提供 const 构造函数，从而可在 const 表达式中使用。

## 实例方法

### computeMaxScrollOffset

```dart
double computeMaxScrollOffset(int childCount)
```

如果总共有 `childCount` 个子级，完整显示所有瓦片所需的滚动范围。

子级数量永远不会为 null。

### getGeometryForChildIndex

```dart
SliverGridGeometry getGeometryForChildIndex(int index)
```

给定索引处子级的尺寸和位置。

### getMaxChildIndexForScrollOffset

```dart
int getMaxChildIndexForScrollOffset(double scrollOffset)
```

与此滚动偏移量相交（或位于其之前）的最大子级索引。

### getMinChildIndexForScrollOffset

```dart
int getMinChildIndexForScrollOffset(double scrollOffset)
```

与此滚动偏移量相交（或位于其之后）的最小子级索引。
