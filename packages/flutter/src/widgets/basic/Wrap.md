---
title: Wrap
slug: Wrap-class
---

一个将其子组件以多行水平或垂直方式排列的组件。

[Wrap] 会布局每个子组件，并尝试将该子组件沿主轴（由 [direction] 指定）放置在前一个子组件旁边，两者之间留出 [spacing] 的间距。如果空间不足以容纳该子组件，[Wrap] 会在交叉轴方向上，紧邻现有子组件创建一个新的_行（run）_。

在所有子组件都被分配到各行之后，行内的子组件会根据 [alignment] 沿主轴定位，并根据 [crossAxisAlignment] 沿交叉轴定位。

各行本身随后会根据 [runSpacing] 和 [runAlignment] 沿交叉轴定位。

{@youtube 560 315 https://www.youtube.com/watch?v=z5iw2SeFx2M}

{@tool snippet}

这个示例在一个 [Wrap] 中渲染了代表四位联系人的一些 [Chip]，使它们在必要时自动换行排列。

```dart
Wrap(
  spacing: 8.0, // gap between adjacent chips
  runSpacing: 4.0, // gap between lines
  children: <Widget>[
    Chip(
      avatar: CircleAvatar(backgroundColor: Colors.blue.shade900, child: const Text('AH')),
      label: const Text('Hamilton'),
    ),
    Chip(
      avatar: CircleAvatar(backgroundColor: Colors.blue.shade900, child: const Text('ML')),
      label: const Text('Lafayette'),
    ),
    Chip(
      avatar: CircleAvatar(backgroundColor: Colors.blue.shade900, child: const Text('HM')),
      label: const Text('Mulligan'),
    ),
    Chip(
      avatar: CircleAvatar(backgroundColor: Colors.blue.shade900, child: const Text('JL')),
      label: const Text('Laurens'),
    ),
  ],
)
```

{@end-tool}

另请参阅：

- [Row]，将子组件排列在一行中，并可控制它们的对齐方式和间距。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const Wrap({
  Key? key,
  Axis direction = Axis.horizontal,
  WrapAlignment alignment = WrapAlignment.start,
  double spacing = 0.0,
  WrapAlignment runAlignment = WrapAlignment.start,
  double runSpacing = 0.0,
  WrapCrossAlignment crossAxisAlignment = WrapCrossAlignment.start,
  TextDirection? textDirection,
  VerticalDirection verticalDirection = VerticalDirection.down,
  Clip clipBehavior = Clip.none,
  List<Widget> children,
})
```

创建一个 wrap 布局。

默认情况下，wrap 布局是水平方向的，子组件和各行都对齐到起始位置。

如果存在周边环境的 [Directionality]，[textDirection] 参数默认使用该值。如果没有周边环境的方向性，而又需要文本方向来决定子组件的排布方向，或者用来消除主轴或交叉轴方向上 `start`、`end` 值的歧义，那么 [textDirection] 不能为空。

## 实例属性

### alignment

一行内的子组件应如何沿主轴放置。

例如，如果 [alignment] 是 [WrapAlignment.center]，每一行中的子组件会在该行的主轴方向上居中分组排列。

默认为 [WrapAlignment.start]。

另请参阅：

- [runAlignment]，控制各行之间在交叉轴方向上的相对位置。
- [crossAxisAlignment]，控制每行内子组件之间在交叉轴方向上的相对位置。

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.none]。

### crossAxisAlignment

一行内的子组件应如何在交叉轴方向上相对彼此对齐。

例如，如果将其设为 [WrapCrossAlignment.end]，且 [direction] 为 [Axis.horizontal]，那么每行内子组件的底边会与该行的底边对齐。

默认为 [WrapCrossAlignment.start]。

另请参阅：

- [alignment]，控制每行内子组件之间在主轴方向上的相对位置。
- [runAlignment]，控制各行之间在交叉轴方向上的相对位置。

### direction

用作主轴的方向。

例如，如果 [direction] 为 [Axis.horizontal]（默认值），子组件会在水平方向上一个挨一个排列在同一行内，直到可用的水平空间被耗尽，此时后续的子组件会被放置在与前一行垂直相邻的新行中。

### runAlignment

各行本身应如何在交叉轴方向上放置。

例如，如果 [runAlignment] 是 [WrapAlignment.center]，各行会在整个 [Wrap] 的交叉轴方向上居中分组排列。

默认为 [WrapAlignment.start]。

另请参阅：

- [alignment]，控制每行内子组件之间在主轴方向上的相对位置。
- [crossAxisAlignment]，控制每行内子组件之间在交叉轴方向上的相对位置。

### runSpacing

各行本身在交叉轴方向上应保留多少间距。

例如，如果 [runSpacing] 为 10.0，各行在交叉轴方向上至少会间隔 10.0 个逻辑像素。

如果整个 [Wrap] 中还有额外的空闲空间（例如，因为 wrap 有一个未被填满的最小尺寸），额外的空闲空间会根据 [runAlignment] 进行分配。

默认为 0.0。

### spacing

一行内的子组件在主轴方向上应保留多少间距。

例如，如果 [spacing] 为 10.0，子组件在主轴方向上至少会间隔 10.0 个逻辑像素。

如果某一行内还有额外的空闲空间（例如，因为 wrap 有一个未被填满的最小尺寸，或者因为某些行比其他行长），额外的空闲空间会根据 [alignment] 进行分配。

默认为 0.0。

### textDirection

决定子组件在水平方向上的排布顺序，以及如何解释水平方向上的 `start` 和 `end`。

默认为周边环境中的 [Directionality]。

如果 [direction] 为 [Axis.horizontal]，该属性控制子组件的定位顺序（从左到右或从右到左），以及 [alignment] 属性的 [WrapAlignment.start] 和 [WrapAlignment.end] 值的含义。

如果 [direction] 为 [Axis.horizontal]，且 [alignment] 为 [WrapAlignment.start] 或 [WrapAlignment.end]，或者子组件不止一个，那么 [textDirection]（或周边环境中的 [Directionality]）不能为空。

如果 [direction] 为 [Axis.vertical]，该属性控制各行的定位顺序，以及 [runAlignment] 属性的 [WrapAlignment.start] 和 [WrapAlignment.end] 值的含义，还有 [crossAxisAlignment] 属性的 [WrapCrossAlignment.start] 和 [WrapCrossAlignment.end] 值的含义。

如果 [direction] 为 [Axis.vertical]，且 [runAlignment] 为 [WrapAlignment.start] 或 [WrapAlignment.end]，或 [crossAxisAlignment] 为 [WrapCrossAlignment.start] 或 [WrapCrossAlignment.end]，或者子组件不止一个，那么 [textDirection]（或周边环境中的 [Directionality]）不能为空。

### verticalDirection

决定子组件在垂直方向上的排布顺序，以及如何解释垂直方向上的 `start` 和 `end`。

如果 [direction] 为 [Axis.vertical]，该属性控制子组件的绘制顺序（向下或向上），以及 [alignment] 属性的 [WrapAlignment.start] 和 [WrapAlignment.end] 值的含义。

如果 [direction] 为 [Axis.vertical]，且 [alignment] 为 [WrapAlignment.start] 或 [WrapAlignment.end]，或者子组件不止一个，那么 [verticalDirection] 不能为空。

如果 [direction] 为 [Axis.horizontal]，该属性控制各行的定位顺序，以及 [runAlignment] 属性的 [WrapAlignment.start] 和 [WrapAlignment.end] 值的含义，还有 [crossAxisAlignment] 属性的 [WrapCrossAlignment.start] 和 [WrapCrossAlignment.end] 值的含义。

如果 [direction] 为 [Axis.horizontal]，且 [runAlignment] 为 [WrapAlignment.start] 或 [WrapAlignment.end]，或 [crossAxisAlignment] 为 [WrapCrossAlignment.start] 或 [WrapCrossAlignment.end]，或者子组件不止一个，那么 [verticalDirection] 不能为空。
