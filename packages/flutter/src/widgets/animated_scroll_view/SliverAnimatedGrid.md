---
title: SliverAnimatedGrid
slug: SliverAnimatedGrid-class
---

在条目插入或移除时会对其进行动画处理的 [SliverGrid]。

该组件的 [SliverAnimatedGridState] 可用于动态插入或移除条目。要获取 [SliverAnimatedGridState]，可以提供一个 [GlobalKey]，也可以在条目的输入回调中使用静态方法 [SliverAnimatedGrid.of]。

{@tool dartpad}
本示例应用使用 [SliverAnimatedGrid]，在向网格中添加或移除条目时呈现动画效果。

** See code in examples/api/lib/widgets/animated_grid/sliver_animated_grid.0.dart **
{@end-tool}

另请参阅：

- [AnimatedGrid]，一个非 sliver 的可滚动容器，在网格中插入或移除条目时会对其进行动画处理。
- [SliverGrid]，在网格中插入或移除条目时不会对其进行动画处理。
- [SliverList]，显示一个不带动画的条目列表。
- [SliverAnimatedList]，对列表（而非网格）中添加和移除的条目进行动画处理。

## 构造函数

### new

```dart
const SliverAnimatedGrid({
  Key? key,
  required AnimatedItemBuilder itemBuilder,
  required SliverGridDelegate gridDelegate,
  ChildIndexGetter? findChildIndexCallback,
  int initialItemCount = 0,
})
```

创建一个在条目插入或移除时会对其进行动画处理的 [SliverGrid]。

## 静态方法

### maybeOf

```dart
SliverAnimatedGridState? maybeOf(BuildContext context)
```

包含给定 context 的、该类最近实例的 state。

该方法通常由 [SliverAnimatedGrid] 的条目组件用来响应用户输入而插入或移除条目。

如果给定的 context 周围没有 [SliverAnimatedGrid]，此函数将返回 null。

该方法可能开销较大（它会遍历 element 树）。

另请参阅：

- [of]，功能类似的函数，但如果找不到 [SliverAnimatedGrid] 祖先会抛出异常。

### of

```dart
SliverAnimatedGridState of(BuildContext context)
```

包含给定 context 的、该类最近实例的 state。

该方法通常由 [SliverAnimatedGrid] 的条目组件用来响应用户输入而插入或移除条目。

如果给定的 context 周围没有 [SliverAnimatedGrid]，此函数会在调试模式下触发断言，在发布模式下抛出异常。

该方法可能开销较大（它会遍历 element 树）。

另请参阅：

- [maybeOf]，功能类似的函数，但如果找不到 [SliverAnimatedGrid] 祖先会返回 null。

## 实例属性

### gridDelegate

{@macro flutter.widgets.AnimatedGrid.gridDelegate}
