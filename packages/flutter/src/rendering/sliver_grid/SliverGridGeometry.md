---
title: SliverGridGeometry
slug: SliverGridGeometry-class
---

描述某个子级在 [RenderSliverGrid] 中的放置方式。

此类与 [Rect] 类似，都给出了二维位置和二维尺寸，但与方向无关。

{@tool dartpad}
此示例展示了自定义 [SliverGridLayout] 如何使用 [SliverGridGeometry] 来布局子级。

** See code in examples/api/lib/widgets/scroll_view/grid_view.0.dart **
{@end-tool}

另请参阅：

- [SliverGridLayout]，表示网格中所有瓦片的几何信息。
- [SliverGridLayout.getGeometryForChildIndex]，返回此对象以描述子级的放置方式。
- [RenderSliverGrid]，在其 [RenderSliverGrid.performLayout] 方法中使用此类。

## 构造函数

### new

```dart
const SliverGridGeometry({
  required double scrollOffset,
  required double crossAxisOffset,
  required double mainAxisExtent,
  required double crossAxisExtent,
})
```

创建一个描述子级在 [RenderSliverGrid] 中放置方式的对象。

## 实例属性

### crossAxisExtent

该子级在非滚动轴方向上的范围。

如果滚动轴是垂直方向，此范围是子级的宽度。如果滚动轴是水平方向，此范围是子级的高度。

### crossAxisOffset

该子级在非滚动轴方向上的偏移量。

如果滚动轴是垂直方向，此偏移量是从父级最左边缘到子级最左边缘的距离。如果滚动轴是水平方向，此偏移量是从父级最顶边缘到子级最顶边缘的距离。

### mainAxisExtent

该子级在滚动轴方向上的范围。

如果滚动轴是垂直方向，此范围是子级的高度。如果滚动轴是水平方向，此范围是子级的宽度。

### scrollOffset

该子级前导边缘相对于父级前导边缘的滚动偏移量。

### trailingScrollOffset

no setter
该子级尾随边缘相对于父级前导边缘的滚动偏移量。

## 实例方法

### getBoxConstraints

```dart
BoxConstraints getBoxConstraints(SliverConstraints constraints)
```

在给定 [SliverConstraints] 的情况下，返回一个强制子级具有所需尺寸的紧约束 [BoxConstraints]。
