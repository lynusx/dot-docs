---
title: RenderWrap
slug: RenderWrap-class
---

以多个水平或垂直"行（run）"显示其子级。

[RenderWrap] 会布局每个子级，并尝试将该子级沿 [direction] 指定的主轴方向紧邻上一个子级放置，两者之间留出 [spacing] 的间距。如果空间不足以容纳该子级，[RenderWrap] 会在交叉轴方向上、紧邻已有子级创建一个新的_行_。

将所有子级分配到各行之后，行内的子级会按 [alignment] 在主轴方向上定位，并按 [crossAxisAlignment] 在交叉轴方向上定位。

各行本身随后会按 [runSpacing] 和 [runAlignment] 在交叉轴方向上定位。

## 构造函数

### new

```dart
RenderWrap({
  List<RenderBox>? children,
  Axis direction = Axis.horizontal,
  WrapAlignment alignment = WrapAlignment.start,
  double spacing = 0.0,
  WrapAlignment runAlignment = WrapAlignment.start,
  double runSpacing = 0.0,
  WrapCrossAlignment crossAxisAlignment = WrapCrossAlignment.start,
  TextDirection? textDirection,
  VerticalDirection verticalDirection = VerticalDirection.down,
  Clip clipBehavior = Clip.none,
})
```

创建一个 wrap 渲染对象。

默认情况下，wrap 布局是水平的，子级和各行都对齐到起始端。

## 实例属性

### alignment

no setter
一行内的子级应如何在主轴方向上放置。

例如，如果 [alignment] 为 [WrapAlignment.center]，每一行内的子级会在主轴方向上聚集在该行的中间。

默认为 [WrapAlignment.start]。

另请参阅：

- [runAlignment]，控制各行在交叉轴方向上彼此如何放置。
- [crossAxisAlignment]，控制每行内的子级在交叉轴方向上彼此如何放置。

### clipBehavior

no setter
{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.none]。

### crossAxisAlignment

no setter
一行内的子级在交叉轴方向上应如何相对彼此对齐。

例如，如果将其设为 [WrapCrossAlignment.end]，且 [direction] 为 [Axis.horizontal]，那么每行内子级的底边会与该行的底边对齐。

默认为 [WrapCrossAlignment.start]。

另请参阅：

- [alignment]，控制每行内的子级在主轴方向上彼此如何放置。
- [runAlignment]，控制各行在交叉轴方向上彼此如何放置。

### direction

no setter
用作主轴的方向。

例如，如果 [direction] 为默认值 [Axis.horizontal]，子级会在一个水平行中相邻放置，直到可用的水平空间被耗尽，此时后续的子级会被放置在与上一行垂直相邻的新行中。

### runAlignment

no setter
各行本身应如何在交叉轴方向上放置。

例如，如果 [runAlignment] 为 [WrapAlignment.center]，各行会在整个 [RenderWrap] 的交叉轴方向上聚集在中间。

默认为 [WrapAlignment.start]。

另请参阅：

- [alignment]，控制每行内的子级在主轴方向上彼此如何放置。
- [crossAxisAlignment]，控制每行内的子级在交叉轴方向上彼此如何放置。

### runSpacing

no setter
各行本身之间在交叉轴方向上应留出多少空间。

例如，如果 [runSpacing] 为 10.0，各行在交叉轴方向上至少会间隔 10.0 逻辑像素。

如果整个 [RenderWrap] 中还有额外的空余空间（例如，因为该 wrap 有一个未被填满的最小尺寸），额外的空余空间会按 [runAlignment] 分配。

默认为 0.0。

### spacing

no setter
一行内的子级之间在主轴方向上应留出多少空间。

例如，如果 [spacing] 为 10.0，子级在主轴方向上至少会间隔 10.0 逻辑像素。

如果某一行中还有额外的空余空间（例如，因为该 wrap 有一个未被填满的最小尺寸，或者因为某些行比其他行更长），额外的空余空间会按 [alignment] 分配。

默认为 0.0。

### textDirection

no setter
决定子级在水平方向上的排列顺序，以及如何解释水平方向上的 `start` 和 `end`。

如果 [direction] 为 [Axis.horizontal]，此值会控制子级的定位顺序（从左到右还是从右到左），以及 [alignment] 属性的 [WrapAlignment.start] 和 [WrapAlignment.end] 取值的含义。

如果 [direction] 为 [Axis.horizontal]，并且 [alignment] 为 [WrapAlignment.start] 或 [WrapAlignment.end]，或者子级数量超过一个，那么 [textDirection] 不能为 null。

如果 [direction] 为 [Axis.vertical]，此值会控制各行的定位顺序、[runAlignment] 属性的 [WrapAlignment.start] 和 [WrapAlignment.end] 取值的含义，以及 [crossAxisAlignment] 属性的 [WrapCrossAlignment.start] 和 [WrapCrossAlignment.end] 取值的含义。

如果 [direction] 为 [Axis.vertical]，并且 [runAlignment] 为 [WrapAlignment.start] 或 [WrapAlignment.end]，或 [crossAxisAlignment] 为 [WrapCrossAlignment.start] 或 [WrapCrossAlignment.end]，或者子级数量超过一个，那么 [textDirection] 不能为 null。

### verticalDirection

no setter
决定子级在垂直方向上的排列顺序，以及如何解释垂直方向上的 `start` 和 `end`。

如果 [direction] 为 [Axis.vertical]，此值会控制子级的绘制顺序（从上到下还是从下到上），以及 [alignment] 属性的 [WrapAlignment.start] 和 [WrapAlignment.end] 取值的含义。

如果 [direction] 为 [Axis.vertical]，并且 [alignment] 为 [WrapAlignment.start] 或 [WrapAlignment.end]，或者子级数量超过一个，那么 [verticalDirection] 不能为 null。

如果 [direction] 为 [Axis.horizontal]，此值会控制各行的定位顺序、[runAlignment] 属性的 [WrapAlignment.start] 和 [WrapAlignment.end] 取值的含义，以及 [crossAxisAlignment] 属性的 [WrapCrossAlignment.start] 和 [WrapCrossAlignment.end] 取值的含义。

如果 [direction] 为 [Axis.horizontal]，并且 [runAlignment] 为 [WrapAlignment.start] 或 [WrapAlignment.end]，或 [crossAxisAlignment] 为 [WrapCrossAlignment.start] 或 [WrapCrossAlignment.end]，或者子级数量超过一个，那么 [verticalDirection] 不能为 null。
