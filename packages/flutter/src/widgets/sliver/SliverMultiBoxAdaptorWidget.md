---
title: SliverMultiBoxAdaptorWidget
slug: SliverMultiBoxAdaptorWidget-class
---

拥有多个盒模型子组件的 sliver 的基类。

帮助子类使用 [SliverChildDelegate] 懒加载构建子组件。

由 [delegate] 返回的组件会被缓存，只有当该委托发生变化，且新委托的 [SliverChildDelegate.shouldRebuild] 方法返回 true 时，才会重新查询该委托。

## 构造函数

### new

```dart
const SliverMultiBoxAdaptorWidget({
  Key? key,
  required SliverChildDelegate delegate,
})
```

为子类初始化字段。

## 实例属性

### delegate

{@template flutter.widgets.SliverMultiBoxAdaptorWidget.delegate}
为该组件提供子组件的委托。

子组件通过该委托懒加载构建，以避免创建超出 [Viewport] 可见范围的子组件。

## 在 [Viewport] 中使用多个委托

如果在同一个滚动视图中使用了多个委托，那么每个委托的第一个子组件始终会被布局，即使它超出了当前可见区域。这是因为至少需要一个子组件才能估算整个滚动视图的最大滚动偏移量，因为它会利用当前已构建的子组件来估算剩余子组件的范围。

另请参阅：

- [SliverChildBuilderDelegate] 和 [SliverChildListDelegate]：[SliverChildDelegate] 的常用子类，分别使用构建器回调和显式子组件列表。
  {@endtemplate}

## 实例方法

### estimateMaxScrollOffset

```dart
double? estimateMaxScrollOffset(
  SliverConstraints? constraints,
  int firstIndex,
  int lastIndex,
  double leadingScrollOffset,
  double trailingScrollOffset,
)
```

返回对所有子组件的最大滚动范围的估计值。

如果子类对其最大滚动范围有额外信息，应重写该函数。

该函数被 [SliverMultiBoxAdaptorElement] 用于实现部分 [RenderSliverBoxChildManager] API。

默认实现会通过 [delegate] 的 [SliverChildDelegate.estimateMaxScrollOffset] 方法进行委托处理。
