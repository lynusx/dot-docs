---
title: AnimatedList
slug: AnimatedList-class
---

在条目插入或移除时会对其进行动画处理的可滚动容器。

该组件的 [AnimatedListState] 可用于动态插入或移除条目。要获取 [AnimatedListState]，可以提供一个 [GlobalKey]，也可以在条目的输入回调中使用静态方法 [of]。

该组件与由 [ListView.builder] 创建的组件类似。

{@youtube 560 315 https://www.youtube.com/watch?v=ZtfItHwFlZ8}

{@tool dartpad}
本示例应用使用 [AnimatedList]，在向列表中添加或移除条目时呈现动画效果。

** See code in examples/api/lib/widgets/animated_list/animated_list.0.dart **
{@end-tool}

默认情况下，[AnimatedList] 会自动为列表可滚动区域的边界添加内边距，以避开 [MediaQuery] 内边距所指示的局部遮挡。要避免这种行为，可将 [padding] 属性重写为零。

{@tool snippet}
以下示例演示如何使用 [MediaQuery.removePadding] 重写默认的顶部与底部内边距。

```dart
Widget myWidget(BuildContext context) {
  return MediaQuery.removePadding(
    context: context,
    removeTop: true,
    removeBottom: true,
    child: AnimatedList(
      initialItemCount: 50,
      itemBuilder: (BuildContext context, int index, Animation<double> animation) {
        return Card(
          color: Colors.amber,
          child: Center(child: Text('$index')),
        );
      }
    ),
  );
}
```

{@end-tool}

另请参阅：

- [SliverAnimatedList]，在列表中插入或移除条目时会对其进行动画处理的 sliver。
- [SliverAnimatedGrid]，在网格中插入或移除条目时会对其进行动画处理的 sliver。
- [AnimatedGrid]，一个非 sliver 的可滚动容器，在网格中插入或移除条目时会对其进行动画处理。

## 构造函数

### new

```dart
const AnimatedList({
  Key? key,
  required AnimatedItemBuilder itemBuilder,
  int initialItemCount = 0,
  Axis scrollDirection = Axis.vertical,
  bool reverse = false,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  bool shrinkWrap = false,
  EdgeInsetsGeometry? padding,
  Clip clipBehavior = Clip.hardEdge,
  ScrollCacheExtent? scrollCacheExtent,
})
```

创建一个在条目插入或移除时会对其进行动画处理的可滚动容器。

### separated

```dart
AnimatedList.separated({
  Key? key,
  required AnimatedItemBuilder itemBuilder,
  required AnimatedItemBuilder separatorBuilder,
  required AnimatedItemBuilder? removedSeparatorBuilder,
  int initialItemCount = 0,
  Axis scrollDirection = Axis.vertical,
  bool reverse = false,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  bool shrinkWrap = false,
  EdgeInsetsGeometry? padding,
  Clip clipBehavior = Clip.hardEdge,
  ScrollCacheExtent? scrollCacheExtent,
})
```

在条目插入或移除时会对其（含分隔符）进行动画处理的可滚动容器。

该组件的 [AnimatedListState] 可用于动态插入或移除条目。要获取 [AnimatedListState]，可以提供一个 [GlobalKey]，也可以在条目的输入回调中使用静态方法 [of]。

该组件与由 [ListView.separated] 创建的组件类似。

{@tool dartpad}
本示例应用使用 [AnimatedList.separated]，在向列表中添加或移除条目时呈现动画效果。

** See code in examples/api/lib/widgets/animated_list/animated_list_separated.0.dart **
{@end-tool}

默认情况下，[AnimatedList.separated] 会自动为列表可滚动区域的边界添加内边距，以避开 [MediaQuery] 内边距所指示的局部遮挡。要避免这种行为，可将 [padding] 属性重写为零。

{@tool snippet}
以下示例演示如何使用 [MediaQuery.removePadding] 重写默认的顶部与底部内边距。

```dart
Widget myWidget(BuildContext context) {
  return MediaQuery.removePadding(
    context: context,
    removeTop: true,
    removeBottom: true,
    child: AnimatedList.separated(
      initialItemCount: 50,
      itemBuilder: (BuildContext context, int index, Animation<double> animation) {
        return Card(
          color: Colors.amber,
          child: Center(child: Text('$index')),
        );
      },
      separatorBuilder: (BuildContext context, int index, Animation<double> animation) {
        return const SizedBox(
          height: 1.0,
          width: double.infinity,
          child: ColoredBox(color: Color(0xFF000000)),
        );
      },
      removedSeparatorBuilder: (BuildContext context, int index, Animation<double> animation) {
        return const SizedBox(
          height: 1.0,
          width: double.infinity,
          child: ColoredBox(color: Color(0xFF000000)),
        );
      }
    ),
  );
}
```

{@end-tool}

另请参阅：

- [SliverAnimatedList]，在列表中插入或移除条目时会对其进行动画处理的 sliver。
- [SliverAnimatedGrid]，在网格中插入或移除条目时会对其进行动画处理的 sliver。
- [AnimatedGrid]，一个非 sliver 的可滚动容器，在网格中插入或移除条目时会对其进行动画处理。
- [AnimatedList]，对列表（而非网格）中添加和移除的条目进行动画处理。

## 静态方法

### maybeOf

```dart
AnimatedListState? maybeOf(BuildContext context)
```

包含给定 context 的、最近的 [AnimatedList] 实例所对应的 [AnimatedListState]。

该方法通常由 [AnimatedList] 的条目组件用来响应用户输入而插入或移除条目。

如果给定的 context 周围没有 [AnimatedList]，此函数将返回 null。

该方法可能开销较大（它会遍历 element 树）。

该方法不会创建依赖关系，因此当 state 发生变化时不会导致重建。

另请参阅：

- [of]，功能类似的函数，但如果找不到 [AnimatedList] 祖先会抛出异常。

### of

```dart
AnimatedListState of(BuildContext context)
```

包含给定 context 的、该类最近实例的 state。

该方法通常由 [AnimatedList] 的条目组件用来响应用户输入而插入或移除条目。

如果给定的 context 周围没有 [AnimatedList]，此函数会在调试模式下触发断言，在发布模式下抛出异常。

该方法可能开销较大（它会遍历 element 树）。

该方法不会创建依赖关系，因此当 state 发生变化时不会导致重建。

另请参阅：

- [maybeOf]，功能类似的函数，但如果找不到 [AnimatedList] 祖先会返回 null。
