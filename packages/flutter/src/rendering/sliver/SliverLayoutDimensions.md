---
title: SliverLayoutDimensions
slug: SliverLayoutDimensions-class
---

Relates the dimensions of the [RenderSliver] during layout.

Used by [ListView.itemExtentBuilder] and [SliverVariedExtentList.itemExtentBuilder].

## 构造函数

### new

```dart
const SliverLayoutDimensions({
  required double scrollOffset,
  required double precedingScrollExtent,
  required double viewportMainAxisExtent,
  required double crossAxisExtent,
})
```

Constructs a [SliverLayoutDimensions] with the specified parameters.

## 实例属性

### crossAxisExtent
The number of pixels in the cross-axis.

For a vertical list, this is the width of the sliver.

### precedingScrollExtent
{@macro flutter.rendering.SliverConstraints.precedingScrollExtent}

### scrollOffset
{@macro flutter.rendering.SliverConstraints.scrollOffset}

### viewportMainAxisExtent
The number of pixels the viewport can display in the main axis.

For a vertical list, this is the height of the viewport.

