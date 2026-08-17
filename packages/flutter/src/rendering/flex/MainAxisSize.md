---
title: MainAxisSize
slug: MainAxisSize-enum
---

主轴方向上应占用多少空间。

在弹性布局过程中，主轴方向上的可用空间会被分配给各子组件。分配完毕后，可能还会剩余一些空闲空间。此值控制在满足传入布局约束的前提下，是最大化还是最小化这部分空闲空间。

另请参阅：

- [Column]、[Row] 和 [Flex]，弹性组件。
- [Expanded] 和 [Flexible]，用于控制弹性组件子组件伸缩性的组件。
- [RenderFlex]，弹性渲染对象。
- [MainAxisAlignment]，控制空闲空间如何分布。

## 枚举值

### min

在满足传入布局约束的前提下，最小化主轴方向上的空闲空间。

如果传入的布局约束具有足够大的 [BoxConstraints.minWidth] 或 [BoxConstraints.minHeight]，仍可能存在非零的空闲空间。

如果传入的布局约束是无界的，并且有任意子组件的 [FlexParentData.flex] 非零、且 fit 为 [FlexFit.tight]（如通过 [Expanded] 设置的那样），[RenderFlex] 会触发断言，因为此时剩余空闲空间将是无限的，而盒子无法被赋予无限大小。

### max

在满足传入布局约束的前提下，最大化主轴方向上的空闲空间。

如果传入的布局约束具有足够小的 [BoxConstraints.maxWidth] 或 [BoxConstraints.maxHeight]，仍可能没有空闲空间。

如果传入的布局约束是无界的，[RenderFlex] 会触发断言，因为此时剩余空闲空间将是无限的，而盒子无法被赋予无限大小。
