---
title: SliverGridDelegateWithFixedCrossAxisCount
slug: SliverGridDelegateWithFixedCrossAxisCount-class
---

创建交叉轴上瓦片数量固定的网格布局。

例如，如果网格是垂直的，此委托会创建一个列数固定的布局；如果网格是水平的，此委托会创建一个行数固定的布局。

此委托创建的网格中，瓦片的尺寸和间距都是相等的。

{@tool dartpad}
以下是使用 [childAspectRatio] 属性的示例。在屏幕宽度为 800.0 的设备上，它会创建一个每个瓦片宽 200.0、高 100.0 的 GridView。

** See code in examples/api/lib/rendering/sliver_grid/sliver_grid_delegate_with_fixed_cross_axis_count.0.dart **
{@end-tool}

{@tool dartpad}
以下是使用 [mainAxisExtent] 属性的示例。在屏幕宽度为 800.0 的设备上，它会创建一个每个瓦片宽 200.0、高 150.0 的 GridView。

** See code in examples/api/lib/rendering/sliver_grid/sliver_grid_delegate_with_fixed_cross_axis_count.1.dart **
{@end-tool}

另请参阅：

- [SliverGridDelegateWithMaxCrossAxisExtent]，创建瓦片有最大交叉轴范围限制的布局。
- [SliverGridDelegate]，创建任意布局。
- [GridView]，可使用此委托控制其瓦片的布局。
- [SliverGrid]，可使用此委托控制其瓦片的布局。
- [RenderSliverGrid]，可使用此委托控制其瓦片的布局。

## 构造函数

### new

```dart
const SliverGridDelegateWithFixedCrossAxisCount({
  required int crossAxisCount,
  double mainAxisSpacing = 0.0,
  double crossAxisSpacing = 0.0,
  double childAspectRatio = 1.0,
  double? mainAxisExtent,
})
```

创建一个生成交叉轴上瓦片数量固定的网格布局的委托。

`mainAxisSpacing`、`mainAxisExtent` 和 `crossAxisSpacing` 参数不能为负数。`crossAxisCount` 和 `childAspectRatio` 参数必须大于零。

## 实例属性

### childAspectRatio

每个子级交叉轴范围与主轴范围的比值。

### crossAxisCount

交叉轴方向上的子级数量。

### crossAxisSpacing

沿交叉轴方向，每个子级之间的逻辑像素数。

### mainAxisExtent

每个瓦片在主轴方向上的范围。如果提供了此值，它会决定每个瓦片在主轴方向上所占的逻辑像素数。

如果为 null，则改用 [childAspectRatio]。

### mainAxisSpacing

沿主轴方向，每个子级之间的逻辑像素数。
