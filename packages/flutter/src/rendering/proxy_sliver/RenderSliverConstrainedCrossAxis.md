---
title: RenderSliverConstrainedCrossAxis
slug: RenderSliverConstrainedCrossAxis-class
---

将交叉轴约束应用于其 Sliver 子组件。

此渲染对象接收一个 [maxExtent] 参数，并使用 [maxExtent] 与父级 [SliverConstraints.crossAxisExtent] 两者中较小的值，作为传递给 Sliver 子组件的 [SliverConstraints] 的交叉轴范围。

## 构造函数

### new

```dart
RenderSliverConstrainedCrossAxis({required double maxExtent})
```

创建一个约束其 Sliver 子组件交叉轴范围的渲染对象。

[maxExtent] 参数必须为非负数。

## 实例属性

### maxExtent

无设置器（setter）
应用于 Sliver 子组件的交叉轴范围。

此值必须为非负数。
