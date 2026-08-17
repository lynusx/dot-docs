---
title: CrossAxisAlignment
slug: CrossAxisAlignment-enum
---

在弹性布局（flex layout）中，子组件应如何沿交叉轴（cross axis）排列。

另请参阅：

- [Column]、[Row] 和 [Flex]，弹性组件。
- [Flex.crossAxisAlignment]，弹性组件上具有此类型的属性。
- [RenderFlex]，弹性渲染对象。

## 枚举值

### start

将子组件放置在交叉轴的起始一侧，使其起始边与交叉轴的起始边对齐。

例如，在一个 [TextDirection] 为 [TextDirection.ltr] 的列（column，即主轴为垂直方向的弹性布局）中，此值会使子组件的左边缘与该列的左边缘对齐。

如果此值用于水平方向，则必须有可用的 [TextDirection] 来确定起始位置是左侧还是右侧。

如果此值用于垂直方向，则必须有可用的 [VerticalDirection] 来确定起始位置是顶部还是底部。

### end

将子组件尽可能靠近交叉轴的末端放置。

例如，在一个 [TextDirection] 为 [TextDirection.ltr] 的列（column，即主轴为垂直方向的弹性布局）中，此值会使子组件的右边缘与该列的右边缘对齐。

如果此值用于水平方向，则必须有可用的 [TextDirection] 来确定末端位置是左侧还是右侧。

如果此值用于垂直方向，则必须有可用的 [VerticalDirection] 来确定末端位置是顶部还是底部。

### center

将子组件放置在使其中心与交叉轴中点对齐的位置。

这是默认的交叉轴对齐方式。

### stretch

要求子组件填满交叉轴。

这会使传递给子组件的约束在交叉轴方向上是紧约束（tight）。

### baseline

沿交叉轴放置子组件，使其基线（baseline）对齐。

如果主轴为水平方向（如 [Row]）且子组件主要包含文本，可以考虑使用此值。如果不同子组件中的文本具有不同的字体度量（例如 [TextStyle.fontSize] 或其他 [TextStyle] 属性不同，或者由于使用了不同的书写系统而使用了不同的字体），那么此值通常比其他 [CrossAxisAlignment] 取值能产生更好的视觉对齐效果，因为其他取值不使用文本在其边界框内垂直位置的相关信息。

组件的基线通常是其所包含的第一个 [Text] 或 [RichText] 组件中第一段文本的印刷学基线（如果存在的话）。印刷学基线是用于对齐文本的一条水平线，由每种字体自行指定；对于字母书写系统，它通常沿字母底部延伸，不包括任何下伸部分。

由于基线始终是水平的，此对齐方式适用于水平主轴（如 [Row]）。如果主轴是垂直方向（如 [Column]），则此值会被当作 [start] 处理。

对于水平主轴，如果传递给弹性布局的最小高度约束超过了交叉轴的固有高度，子组件会在保持基线对齐的前提下尽可能靠上放置。换句话说，多余的空间会留在所有子组件下方。

未报告基线的子组件会靠顶部对齐。

另请参阅：

- [RenderBox.getDistanceToBaseline]，定义了一个盒子的基线。
- [IgnoreBaseline]，可用于在基线对齐时忽略某个子组件。
