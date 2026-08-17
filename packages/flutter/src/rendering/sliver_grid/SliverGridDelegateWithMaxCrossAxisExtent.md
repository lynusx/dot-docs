---
title: SliverGridDelegateWithMaxCrossAxisExtent
slug: SliverGridDelegateWithMaxCrossAxisExtent-class
---

创建瓦片各自具有最大交叉轴范围限制的网格布局。

此委托会为瓦片选取一个尽可能大的交叉轴范围，同时满足以下条件：

- 该范围能整除网格的交叉轴范围。
- 该范围至多为 [maxCrossAxisExtent]。

例如，如果网格是垂直的，网格宽度为 500.0 像素，[maxCrossAxisExtent] 为 150.0，此委托会创建一个 4 列、每列宽 125.0 像素的网格。

此委托创建的网格中，瓦片的尺寸和间距都是相等的。

另请参阅：

- [SliverGridDelegateWithFixedCrossAxisCount]，创建交叉轴上瓦片数量固定的布局。
- [SliverGridDelegate]，创建任意布局。
- [GridView]，可使用此委托控制其瓦片的布局。
- [SliverGrid]，可使用此委托控制其瓦片的布局。
- [RenderSliverGrid]，可使用此委托控制其瓦片的布局。

## 构造函数

### new

```dart
const SliverGridDelegateWithMaxCrossAxisExtent({
  required double maxCrossAxisExtent,
  double mainAxisSpacing = 0.0,
  double crossAxisSpacing = 0.0,
  double childAspectRatio = 1.0,
  double? mainAxisExtent,
})
```

创建一个生成瓦片有最大交叉轴范围限制的网格布局的委托。

[maxCrossAxisExtent]、[mainAxisExtent]、[mainAxisSpacing] 和 [crossAxisSpacing] 参数不能为负数。[childAspectRatio] 参数必须大于零。

## 实例属性

### childAspectRatio

每个子级交叉轴范围与主轴范围的比值。

### crossAxisSpacing

沿交叉轴方向，每个子级之间的逻辑像素数。

### mainAxisExtent

每个瓦片在主轴方向上的范围。如果提供了此值，它会决定每个瓦片在主轴方向上所占的逻辑像素数。

如果为 null，则改用 [childAspectRatio]。

### mainAxisSpacing

沿主轴方向，每个子级之间的逻辑像素数。

### maxCrossAxisExtent

瓦片在交叉轴方向上的最大范围。

此委托会为瓦片选取一个尽可能大的交叉轴范围，同时满足以下条件：

- 该范围能整除网格的交叉轴范围。
- 该范围至多为 [maxCrossAxisExtent]。

例如，如果网格是垂直的，网格宽度为 500.0 像素，[maxCrossAxisExtent] 为 150.0，此委托会创建一个 4 列、每列宽 125.0 像素的网格。
