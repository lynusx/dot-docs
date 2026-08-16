---
title: SliverAnimatedList
slug: SliverAnimatedList-class
---

在条目插入或移除时会对其进行动画处理的 [SliverList]。

该组件的 [SliverAnimatedListState] 可用于动态插入或移除条目。要获取 [SliverAnimatedListState]，可以提供一个 [GlobalKey]，也可以在列表条目的输入回调中使用静态方法 [SliverAnimatedList.of]。

{@tool dartpad}
本示例应用使用 [SliverAnimatedList]，在向列表中添加或移除条目时呈现动画效果。

** See code in examples/api/lib/widgets/animated_list/sliver_animated_list.0.dart **
{@end-tool}

另请参阅：

- [SliverList]，在条目插入或移除时不会对其进行动画处理。
- [AnimatedList]，一个非 sliver 的可滚动容器，在条目插入或移除时会对其进行动画处理。
- [SliverAnimatedGrid]，在网格中插入或移除条目时会对其进行动画处理的 sliver。
- [AnimatedGrid]，一个非 sliver 的可滚动容器，在网格中插入或移除条目时会对其进行动画处理。

## 构造函数

### new

```dart
const SliverAnimatedList({
  Key? key,
  required AnimatedItemBuilder itemBuilder,
  ChildIndexGetter? findChildIndexCallback,
  int initialItemCount = 0,
})
```

创建一个在条目插入或移除时会对其进行动画处理的 [SliverList]。

## 静态方法

### maybeOf

```dart
SliverAnimatedListState? maybeOf(BuildContext context)
```

包含给定 context 的、该类最近实例所对应的 [SliverAnimatedListState]。

该方法通常由 [SliverAnimatedList] 的条目组件用来响应用户输入而插入或移除条目。

如果给定的 context 周围没有 [SliverAnimatedList]，此函数将返回 null。

该方法可能开销较大（它会遍历 element 树）。

该方法不会创建依赖关系，因此当 state 发生变化时不会导致重建。

另请参阅：

- [of]，功能类似的函数，但如果找不到 [SliverAnimatedList] 祖先会抛出异常。

### of

```dart
SliverAnimatedListState of(BuildContext context)
```

包含给定 context 的、该类最近实例所对应的 [SliverAnimatedListState]。

该方法通常由 [SliverAnimatedList] 的条目组件用来响应用户输入而插入或移除条目。

如果给定的 context 周围没有 [SliverAnimatedList]，此函数会在调试模式下触发断言，在发布模式下抛出异常。

该方法可能开销较大（它会遍历 element 树）。

该方法不会创建依赖关系，因此当 state 发生变化时不会导致重建。

另请参阅：

- [maybeOf]，功能类似的函数，但如果找不到 [SliverAnimatedList] 祖先会返回 null。
