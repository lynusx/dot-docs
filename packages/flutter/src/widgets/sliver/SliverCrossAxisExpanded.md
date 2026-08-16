---
title: SliverCrossAxisExpanded
slug: SliverCrossAxisExpanded-class
---

设置在横轴方向上分配空间所用的 flex 因子。

这是一个用于 [SliverCrossAxisGroup] 的 [ParentDataWidget]。在所有 flex 值为 null 或 0 的 sliver（例如 [SliverConstrainedCrossAxis]，它们应自行决定各自的 [SliverGeometry.crossAxisExtent]）完成布局后，剩余空间会按 flex 值的比例分配给 flex 值非零的 sliver 进行布局。

## 构造函数

### new

```dart
const SliverCrossAxisExpanded({
  Key? key,
  required int flex,
  required Widget sliver,
})
```

创建一个为子 sliver 分配 [flex] 值的对象。

提供的 [flex] 值必须大于 0。

## 实例属性

### flex

在布局完横轴受约束的子组件后，用于分配剩余横轴范围的 flex 值。具有 flex 值的子组件会按其 flex 值的比例分配到剩余范围。该值必须是一个介于 0（不含）和无穷大（不含）之间的整数。
