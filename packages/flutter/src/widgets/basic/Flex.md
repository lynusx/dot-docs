---
title: Flex
slug: Flex-class
---

一个将其子组件在一维数组中显示的组件。

[Flex] 组件允许你控制子组件排列所沿的轴（水平或垂直），这个轴被称为_主轴（main axis）_。如果你事先知道主轴方向，那么可以考虑改用 [Row]（水平方向）或 [Column]（垂直方向），因为写法会更简洁。

要让某个子组件沿该组件主轴的 [direction] 方向扩展以填满可用空间，可以用 [Expanded] 组件包裹该子组件。

[Flex] 组件本身不会滚动（通常，[Flex] 中的子组件数量超出可用空间会被视为一个错误）。如果你有一些组件，并希望在空间不足时能够滚动，可以考虑使用 [ListView]。

[Flex] 组件不允许其子组件跨多个水平或垂直的行进行换行。如果需要一个允许子组件换行的组件，可以考虑使用 [Wrap] 组件而不是 [Flex]。

如果你只有一个子组件，那么与其使用 [Flex]、[Row] 或 [Column]，不如考虑使用 [Align] 或 [Center] 来定位该子组件。

## 布局算法

_本节介绍框架是如何渲染 [Flex] 的。_ _关于盒模型布局的入门介绍，请参阅 [BoxConstraints]。_

[Flex] 的布局分六个步骤进行：

1. 对每个 flex 因子为 null 或零的子组件（例如非 [Expanded] 的子组件），使用无界的主轴约束和传入的交叉轴约束进行布局。如果 [crossAxisAlignment] 为 [CrossAxisAlignment.stretch]，则改用与传入的交叉轴最大范围匹配的紧约束（tight constraints）。2. 按 flex 因子将剩余的主轴空间分配给 flex 因子非零的子组件（例如 [Expanded] 的子组件）。例如，flex 因子为 2.0 的子组件获得的主轴空间是 flex 因子为 1.0 的子组件的两倍。3. 对剩余的每个子组件，使用与步骤 1 相同的交叉轴约束进行布局，但不再使用无界的主轴约束，而是根据步骤 2 中分配的空间量来确定最大轴约束。[Flexible.fit] 属性为 [FlexFit.tight] 的子组件会被赋予紧约束（即被强制填满分配的空间），而 [Flexible.fit] 属性为 [FlexFit.loose] 的子组件会被赋予松约束（即不被强制填满分配的空间）。4. [Flex] 的交叉轴范围是其子组件中的最大交叉轴范围（该范围始终满足传入约束）。5. [Flex] 的主轴范围由 [mainAxisSize] 属性决定。如果 [mainAxisSize] 属性为 [MainAxisSize.max]，则 [Flex] 的主轴范围为传入主轴约束中的最大范围。如果 [mainAxisSize] 属性为 [MainAxisSize.min]，则 [Flex] 的主轴范围为各子组件主轴范围之和（并受传入约束限制）。6. 根据 [mainAxisAlignment] 和 [crossAxisAlignment] 确定每个子组件的位置。例如，如果 [mainAxisAlignment] 为 [MainAxisAlignment.spaceBetween]，那么任何未分配给子组件的主轴空间都会被平均分配并放置在各子组件之间。

另请参阅：

- [Row]，该组件固定为水平方向的版本。
- [Column]，该组件固定为垂直方向的版本。
- [Expanded]，用于表示应占据所有剩余空间的子组件。
- [Flexible]，用于表示应共享剩余空间的子组件，其尺寸也可能被缩小（从而留下部分未使用的剩余空间）。
- [Spacer]，一个占据与其 flex 值成比例空间的组件。
- [Wrap]，一个允许其子组件跨多_行（runs）_换行的组件。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const Flex({
  Key? key,
  required Axis direction,
  MainAxisAlignment mainAxisAlignment = MainAxisAlignment.start,
  MainAxisSize mainAxisSize = MainAxisSize.max,
  CrossAxisAlignment crossAxisAlignment = CrossAxisAlignment.center,
  TextDirection? textDirection,
  VerticalDirection verticalDirection = VerticalDirection.down,
  TextBaseline? textBaseline,
  Clip clipBehavior = Clip.none,
  double spacing = 0.0,
  List<Widget> children,
})
```

创建一个 flex 布局。

[direction] 是必需的。

如果 [crossAxisAlignment] 为 [CrossAxisAlignment.baseline]，则 [textBaseline] 不能为 null。

[textDirection] 参数默认为环境中的 [Directionality]（如果存在）。如果没有环境中的 directionality，且需要文本方向来决定子组件的排列方向、或消除主轴或交叉轴方向上 `start`、`end` 取值的歧义，则 [textDirection] 不能为 null。

## 实例属性

### clipBehavior

{@macro flutter.material.Material.clipBehavior}

默认为 [Clip.none]。

### crossAxisAlignment

子组件应如何沿交叉轴排列。

例如，默认值 [CrossAxisAlignment.center] 会让子组件在交叉轴上居中（例如对 [Column] 而言就是水平方向居中）。

当交叉轴为垂直方向（如 [Row] 那样）且子组件包含文本时，可以考虑改用 [CrossAxisAlignment.baseline]。如果不同子组件的文本具有不同的字体度量（例如它们的 [TextStyle.fontSize] 或其他 [TextStyle] 属性不同，或因使用不同文字体系而使用了不同字体），这样通常能取得更好的视觉效果。

### direction

用作主轴的方向。

如果你事先知道该轴的方向，那么可以考虑使用 [Row]（水平方向）或 [Column]（垂直方向）来代替 [Flex]，因为写法会更简洁。（对于 [Row] 和 [Column]，该属性被固定为相应的轴。）

### mainAxisAlignment

子组件应如何沿主轴排列。

例如，默认值 [MainAxisAlignment.start] 会将子组件放置在主轴的起始位置（即 [Row] 的左侧或 [Column] 的顶部）。

### mainAxisSize

在主轴上应占据多少空间。

在为子组件分配空间之后，可能还会剩余一些空闲空间。这个值控制的是在传入布局约束的限制下，是要最大化还是最小化这部分空闲空间。

如果部分子组件的 flex 因子非零（且没有子组件的 fit 为 [FlexFit.loose]），它们会扩展以占用所有可用空间，此时不会有剩余的空闲空间可供最大化或最小化，因此这个值对最终布局没有影响。

### spacing

{@macro flutter.rendering.RenderFlex.spacing}

### textBaseline

如果要按基线对齐各项，使用哪条基线。

如果使用基线对齐，则必须设置该值。因为框架无法_预先_得知正确的基线，所以没有默认值。

### textDirection

决定子组件在水平方向上的排列顺序，以及如何解释水平方向上的 `start` 和 `end`。

默认为环境中的 [Directionality]。

如果 [textDirection] 为 [TextDirection.rtl]，则文本流动方向从右到左开始。否则，如果 [textDirection] 为 [TextDirection.ltr]，则文本流动方向从左到右开始。

如果 [direction] 为 [Axis.horizontal]，该属性控制子组件的定位顺序（从左到右还是从右到左），以及 [mainAxisAlignment] 属性中 [MainAxisAlignment.start] 和 [MainAxisAlignment.end] 取值的含义。

如果 [direction] 为 [Axis.horizontal]，且 [mainAxisAlignment] 为 [MainAxisAlignment.start] 或 [MainAxisAlignment.end]，或者存在多个子组件，则 [textDirection]（或环境中的 [Directionality]）不能为 null。

如果 [direction] 为 [Axis.vertical]，该属性控制 [crossAxisAlignment] 属性中 [CrossAxisAlignment.start] 和 [CrossAxisAlignment.end] 取值的含义。

如果 [direction] 为 [Axis.vertical]，且 [crossAxisAlignment] 为 [CrossAxisAlignment.start] 或 [CrossAxisAlignment.end]，则 [textDirection]（或环境中的 [Directionality]）不能为 null。

### verticalDirection

决定子组件在垂直方向上的排列顺序，以及如何解释垂直方向上的 `start` 和 `end`。

默认为 [VerticalDirection.down]。

如果 [direction] 为 [Axis.vertical]，该属性控制子组件的绘制顺序（自上而下还是自下而上），以及 [mainAxisAlignment] 属性中 [MainAxisAlignment.start] 和 [MainAxisAlignment.end] 取值的含义。

如果 [direction] 为 [Axis.vertical]，且 [mainAxisAlignment] 为 [MainAxisAlignment.start] 或 [MainAxisAlignment.end]，或者存在多个子组件，则 [verticalDirection] 不能为 null。

如果 [direction] 为 [Axis.horizontal]，该属性控制 [crossAxisAlignment] 属性中 [CrossAxisAlignment.start] 和 [CrossAxisAlignment.end] 取值的含义。

如果 [direction] 为 [Axis.horizontal]，且 [crossAxisAlignment] 为 [CrossAxisAlignment.start] 或 [CrossAxisAlignment.end]，则 [verticalDirection] 不能为 null。

## 实例方法

### getEffectiveTextDirection

```dart
TextDirection? getEffectiveTextDirection(BuildContext context)
```

要传递给 [RenderFlex.textDirection] 的值。

该值由 [textDirection] 属性和环境中的 [Directionality] 派生而来。如果不需要指定文本方向，该值为 null。实际上，除了 [crossAxisAlignment] 不依赖文本方向（不是 `start` 或 `end`）的垂直 flex 组件（例如 [Column]）之外，通常都需要指定方向。特别是，[Row] 始终需要一个文本方向，因为文本方向控制着它的布局顺序。（对于 [Column]，布局顺序由 [verticalDirection] 控制，该值总是会被指定，因为它不依赖 InheritedWidget，且默认为 [VerticalDirection.down]。）

之所以存在这个方法，是为了让创建自己的、派生自 [RenderFlex] 的渲染对象的 [Flex] 子类，也能在必要时才使用提供文本方向的逻辑。
