---
title: SliverConstrainedCrossAxis
slug: SliverConstrainedCrossAxis-class
---

一个约束其 sliver 子组件横轴范围（extent）的 sliver。

[SliverConstrainedCrossAxis] 接受一个 [maxExtent] 参数，并将其作为传递给 sliver 子组件的 [SliverConstraints] 的横轴范围。该组件会确保 [maxExtent] 是一个非负值。

当你想为 sliver 子组件应用自定义的横轴范围约束时，这个组件会很有用，因为 sliver 通常会占满整个横轴范围。

该组件还会将其父数据的 [SliverPhysicalParentData.crossAxisFlex] 设置为 0，以此告知 [SliverCrossAxisGroup] 它不应在横轴方向上进行 flex 伸缩。

{@tool dartpad}
在此示例中，[SliverConstrainedCrossAxis] 会调整其子组件的大小，使横轴范围占用的空间小于实际视口。

** See code in examples/api/lib/widgets/sliver/sliver_constrained_cross_axis.0.dart **
{@end-tool}

另请参阅：

- [SliverCrossAxisGroup]：利用该组件所设置的 0 flex 因子的组件。

## 构造函数

### new

```dart
const SliverConstrainedCrossAxis({
  Key? key,
  required double maxExtent,
  required Widget sliver,
})
```

创建一个约束其 sliver 子组件横轴范围的 sliver。

[maxExtent] 参数是必需的，且必须为非负值。

## 实例属性

### maxExtent

应用于 sliver 子组件的横轴范围。

该值必须为非负值。

### sliver

树中位于该组件下方的组件。

必须是一个 sliver。
