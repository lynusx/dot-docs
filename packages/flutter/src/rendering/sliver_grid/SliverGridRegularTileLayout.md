---
title: SliverGridRegularTileLayout
slug: SliverGridRegularTileLayout-class
---

使用等尺寸、等间距瓦片的 [SliverGridLayout]。

网格不会被直接提供一个 [SliverGridLayout]，而是被提供一个 [SliverGridDelegate]，该委托可以根据当前的 [SliverConstraints] 计算出 [SliverGridLayout]。

此布局被 [SliverGridDelegateWithFixedCrossAxisCount] 和 [SliverGridDelegateWithMaxCrossAxisExtent] 使用。

另请参阅：

- [SliverGridDelegateWithFixedCrossAxisCount]，使用此布局。
- [SliverGridDelegateWithMaxCrossAxisExtent]，使用此布局。
- [SliverGridLayout]，表示任意瓦片布局。
- [SliverGridGeometry]，表示网格中单个瓦片的尺寸和位置。
- [SliverGridDelegate.getLayout]，返回此对象以描述该委托的布局。
- [RenderSliverGrid]，在其 [RenderSliverGrid.performLayout] 方法中使用此类。

## 构造函数

### new

```dart
const SliverGridRegularTileLayout({
  required int crossAxisCount,
  required double mainAxisStride,
  required double crossAxisStride,
  required double childMainAxisExtent,
  required double childCrossAxisExtent,
  required bool reverseCrossAxis,
})
```

创建一个使用等尺寸、等间距瓦片的布局。

所有参数都不能为负数。`crossAxisCount` 参数必须大于零。

## 实例属性

### childCrossAxisExtent

在交叉轴方向上，从一个瓦片的前导边缘到同一瓦片尾随边缘之间的像素数。

### childMainAxisExtent

在主轴方向上，从一个瓦片的前导边缘到同一瓦片尾随边缘之间的像素数。

### crossAxisCount

交叉轴方向上的子级数量。

### crossAxisStride

在交叉轴方向上，从一个瓦片的前导边缘到下一个瓦片前导边缘之间的像素数。

### mainAxisStride

在主轴方向上，从一个瓦片的前导边缘到下一个瓦片前导边缘之间的像素数。

### reverseCrossAxis

子级是否应按交叉轴坐标递增的相反顺序放置。

例如，如果交叉轴是水平方向，当 [reverseCrossAxis] 为 false 时，子级从左到右放置；为 true 时，子级从右到左放置。

通常设为将 [axisDirectionIsReversed] 应用于 [SliverConstraints.crossAxisDirection] 后的返回值。
