---
title: RenderFlex
slug: RenderFlex-class
---

将其子组件以一维数组的方式排列显示。

## 布局算法

_本节描述框架如何让 [RenderFlex] 对其子组件进行定位。_ _关于盒子布局模型的介绍，请参阅 [BoxConstraints]。_

[RenderFlex] 的布局分为六个步骤：

1. 使用无界的主轴约束和传入的交叉轴约束，布局每个弹性系数为 null 或零的子组件。如果 [crossAxisAlignment] 为 [CrossAxisAlignment.stretch]，则改为使用与传入交叉轴最大范围一致的紧约束（tight）。2. 根据非零弹性系数，将主轴方向上的剩余空间按比例分配给具有非零弹性系数的子组件。例如，弹性系数为 2.0 的子组件获得的主轴空间将是弹性系数为 1.0 的子组件的两倍。3. 使用与步骤 1 相同的交叉轴约束，布局剩余的每个子组件；但主轴约束不再是无界的，而是根据步骤 2 中分配到的空间量使用最大轴约束。[Flexible.fit] 属性为 [FlexFit.tight] 的子组件会得到紧约束（即被强制填满已分配的空间），[Flexible.fit] 属性为 [FlexFit.loose] 的子组件会得到松约束（即不被强制填满已分配的空间）。4. [RenderFlex] 的交叉轴范围是所有子组件中交叉轴范围的最大值（这始终能满足传入的约束）。5. [RenderFlex] 的主轴范围由 [mainAxisSize] 属性决定。如果 [mainAxisSize] 属性为 [MainAxisSize.max]，那么 [RenderFlex] 的主轴范围就是传入主轴约束的最大范围。如果 [mainAxisSize] 属性为 [MainAxisSize.min]，那么 [Flex] 的主轴范围就是所有子组件主轴范围之和（在满足传入约束的前提下）。6. 根据 [mainAxisAlignment] 和 [crossAxisAlignment] 确定每个子组件的位置。例如，如果 [mainAxisAlignment] 为 [MainAxisAlignment.spaceBetween]，那么未分配给子组件的主轴空间会被均匀划分并放置在各子组件之间。

另请参阅：

- [Flex]，与之等效的组件。
- [Row] 和 [Column]，[Flex] 针对特定方向的变体。

## 构造函数

### new

```dart
RenderFlex({
  List<RenderBox>? children,
  Axis direction = Axis.horizontal,
  MainAxisSize mainAxisSize = MainAxisSize.max,
  MainAxisAlignment mainAxisAlignment = MainAxisAlignment.start,
  CrossAxisAlignment crossAxisAlignment = CrossAxisAlignment.center,
  TextDirection? textDirection,
  VerticalDirection verticalDirection = VerticalDirection.down,
  TextBaseline? textBaseline,
  Clip clipBehavior = Clip.none,
  double spacing = 0.0,
})
```

创建一个弹性渲染对象。

默认情况下，弹性布局是水平方向的，子组件在主轴上靠起始位置对齐，在交叉轴上居中对齐。

## 实例属性

### clipBehavior

无设置器
{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.none]。

### crossAxisAlignment

无设置器
子组件应如何沿交叉轴放置。

如果 [direction] 为 [Axis.horizontal]，且 [crossAxisAlignment] 为 [CrossAxisAlignment.start] 或 [CrossAxisAlignment.end]，则 [verticalDirection] 不得为 null。

如果 [direction] 为 [Axis.vertical]，且 [crossAxisAlignment] 为 [CrossAxisAlignment.start] 或 [CrossAxisAlignment.end]，则 [textDirection] 不得为 null。

### direction

无设置器
用作主轴的方向。

### mainAxisAlignment

无设置器
子组件应如何沿主轴放置。

如果 [direction] 为 [Axis.horizontal]，且 [mainAxisAlignment] 为 [MainAxisAlignment.start] 或 [MainAxisAlignment.end]，则 [textDirection] 不得为 null。

如果 [direction] 为 [Axis.vertical]，且 [mainAxisAlignment] 为 [MainAxisAlignment.start] 或 [MainAxisAlignment.end]，则 [verticalDirection] 不得为 null。

### mainAxisSize

无设置器
主轴方向上应占用多少空间。

分配空间给子组件之后，可能还会剩余一些空闲空间。此值控制在满足传入布局约束的前提下，是最大化还是最小化这部分空闲空间。

如果部分子组件的弹性系数非零（且没有子组件的 fit 为 [FlexFit.loose]），它们会扩展以占满所有可用空间，此时不会有剩余空闲空间可供最大化或最小化，该值也就不会影响最终布局。

### spacing

无设置器
{@template flutter.rendering.RenderFlex.spacing}
主轴方向上子组件之间要留出多少间距。

间距只应用于主轴方向上各子组件之间。

如果 [spacing] 为 10.0，[mainAxisAlignment] 为 [MainAxisAlignment.start]，那么第一个子组件会放置在主轴起始位置，第二个子组件会在主轴上位于第一个子组件之后 10.0 像素处，以此类推。[spacing] 不会应用在第一个子组件之前或最后一个子组件之后。

如果 [spacing] 为 10.0，[mainAxisAlignment] 为 [MainAxisAlignment.end]，那么最后一个子组件会放置在主轴末端，倒数第二个子组件会在主轴上位于最后一个子组件之前 10.0 像素处，以此类推。[spacing] 不会应用在第一个子组件之前或最后一个子组件之后。

如果 [spacing] 为 10.0，[mainAxisAlignment] 为 [MainAxisAlignment.center]，那么各子组件会在主轴中央放置，子组件之间间隔 10.0 像素。[spacing] 不会应用在第一个子组件之前或最后一个子组件之后。

如果 [spacing] 为 10.0，[mainAxisAlignment] 为 [MainAxisAlignment.spaceBetween]，那么主轴上每个子组件之间至少会有 10.0 像素的间距。如果两个子组件之间的空闲空间为 100.0 像素，那么子组件之间的最小间距为 10.0 像素，剩余的 90.0 像素将作为子组件之间的空闲空间。[spacing] 不会应用在第一个子组件之前或最后一个子组件之后。

如果 [spacing] 为 10.0，[mainAxisAlignment] 为 [MainAxisAlignment.spaceAround]，那么主轴上每个子组件之间至少会有 10.0 像素的间距，剩余的空闲空间会被放置在各子组件之间，以及第一个子组件之前和最后一个子组件之后。[spacing] 不会应用在第一个子组件之前或最后一个子组件之后。

如果 [spacing] 为 10.0，[mainAxisAlignment] 为 [MainAxisAlignment.spaceEvenly]，那么主轴上每个子组件之间至少会有 10.0 像素的间距，剩余的空闲空间会被均匀地放置在各子组件之间，以及第一个子组件之前和最后一个子组件之后。[spacing] 不会应用在第一个子组件之前或最后一个子组件之后。

当 [spacing] 非零时，布局尺寸在主轴方向上会大于所有子组件布局尺寸之和。

当子组件的布局尺寸总和与子组件之间的总间距之和超过主轴上的最大约束时，子组件会发生溢出。例如，如果有两个子组件，最大约束为 100.0 像素，每个子组件的布局尺寸为 50.0 像素，间距为 10.0 像素，那么子组件会溢出 10.0 像素。

默认为 0.0。
{@endtemplate}

### textBaseline

无设置器
如果按基线对齐各项目，应使用哪条基线。

如果 [crossAxisAlignment] 为 [CrossAxisAlignment.baseline]，则此项不得为 null。

### textDirection

无设置器
确定子组件在水平方向上的排列顺序，以及如何解释水平方向上的 `start` 和 `end`。

如果 [direction] 为 [Axis.horizontal]，此属性控制子组件的定位顺序（从左到右还是从右到左），以及 [mainAxisAlignment] 属性中 [MainAxisAlignment.start] 和 [MainAxisAlignment.end] 取值的含义。

如果 [direction] 为 [Axis.horizontal]，且 [mainAxisAlignment] 为 [MainAxisAlignment.start] 或 [MainAxisAlignment.end]，或者子组件数量多于一个，则 [textDirection] 不得为 null。

如果 [direction] 为 [Axis.vertical]，此属性控制 [crossAxisAlignment] 属性中 [CrossAxisAlignment.start] 和 [CrossAxisAlignment.end] 取值的含义。

如果 [direction] 为 [Axis.vertical]，且 [crossAxisAlignment] 为 [CrossAxisAlignment.start] 或 [CrossAxisAlignment.end]，则 [textDirection] 不得为 null。

### verticalDirection

无设置器
确定子组件在垂直方向上的排列顺序，以及如何解释垂直方向上的 `start` 和 `end`。

如果 [direction] 为 [Axis.vertical]，此属性控制子组件的绘制顺序（自上而下还是自下而上），以及 [mainAxisAlignment] 属性中 [MainAxisAlignment.start] 和 [MainAxisAlignment.end] 取值的含义。

如果 [direction] 为 [Axis.vertical]，且 [mainAxisAlignment] 为 [MainAxisAlignment.start] 或 [MainAxisAlignment.end]，或者子组件数量多于一个，则 [verticalDirection] 不得为 null。

如果 [direction] 为 [Axis.horizontal]，此属性控制 [crossAxisAlignment] 属性中 [CrossAxisAlignment.start] 和 [CrossAxisAlignment.end] 取值的含义。

如果 [direction] 为 [Axis.horizontal]，且 [crossAxisAlignment] 为 [CrossAxisAlignment.start] 或 [CrossAxisAlignment.end]，则 [verticalDirection] 不得为 null。
