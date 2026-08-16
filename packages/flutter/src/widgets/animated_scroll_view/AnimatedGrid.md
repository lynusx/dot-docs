---
title: AnimatedGrid
slug: AnimatedGrid-class
---

在网格中插入或移除条目时会对其进行动画处理的可滚动容器。

该组件的 [AnimatedGridState] 可用于动态插入或移除条目。要获取 [AnimatedGridState]，可以提供一个 [GlobalKey]，也可以在条目的输入回调中使用静态方法 [of]。

该组件与由 [GridView.builder] 创建的组件类似。

{@tool dartpad}
本示例应用使用 [AnimatedGrid]，在向网格中添加或移除条目时呈现动画效果。

** See code in examples/api/lib/widgets/animated_grid/animated_grid.0.dart **
{@end-tool}

默认情况下，[AnimatedGrid] 会自动为网格可滚动区域的边界添加内边距，以避开 [MediaQuery] 内边距所指示的局部遮挡。要避免这种行为，可将 [padding] 属性重写为零。

{@tool snippet}
以下示例演示如何使用 [MediaQuery.removePadding] 重写默认的顶部与底部内边距。

```dart
Widget myWidget(BuildContext context) {
  return MediaQuery.removePadding(
    context: context,
    removeTop: true,
    removeBottom: true,
    child: AnimatedGrid(
      gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
        crossAxisCount: 3,
      ),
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

- [SliverAnimatedGrid]，在网格中插入或移除条目时会对其进行动画处理的 sliver。
- [SliverAnimatedList]，对列表（而非网格）中添加和移除的条目进行动画处理的 sliver。
- [AnimatedList]，对列表（而非网格）中添加和移除的条目进行动画处理。

## 构造函数

### new

```dart
const AnimatedGrid({
  Key? key,
  required AnimatedItemBuilder itemBuilder,
  required SliverGridDelegate gridDelegate,
  int initialItemCount = 0,
  Axis scrollDirection = Axis.vertical,
  bool reverse = false,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  EdgeInsetsGeometry? padding,
  Clip clipBehavior = Clip.hardEdge,
  ScrollCacheExtent? scrollCacheExtent,
})
```

创建一个在条目插入或移除时会对其进行动画处理的可滚动容器。

## 静态方法

### maybeOf

```dart
AnimatedGridState? maybeOf(BuildContext context)
```

包含给定 context 的、该类最近实例的 state。

该方法通常由 [AnimatedGrid] 的条目组件用来响应用户输入而插入或移除条目。

如果给定的 context 周围没有 [AnimatedGrid]，此函数将返回 null。

该方法可能开销较大（它会遍历 element 树）。

该方法不会创建依赖关系，因此当 state 发生变化时不会导致重建。

另请参阅：

- [of]，功能类似的函数，但如果找不到 [AnimatedGrid] 祖先会抛出异常。

### of

```dart
AnimatedGridState of(BuildContext context)
```

包含给定 context 的、该类最近实例的 state。

该方法通常由 [AnimatedGrid] 的条目组件用来响应用户输入而插入或移除条目。

如果给定的 context 周围没有 [AnimatedGrid]，此函数会在调试模式下触发断言，在发布模式下抛出异常。

该方法可能开销较大（它会遍历 element 树）。

该方法不会创建依赖关系，因此当 state 发生变化时不会导致重建。

另请参阅：

- [maybeOf]，功能类似的函数，但如果找不到 [AnimatedGrid] 祖先会返回 null。

## 实例属性

### gridDelegate

{@template flutter.widgets.AnimatedGrid.gridDelegate}
控制 [AnimatedGrid] 内子级布局的 delegate。

另请参阅：

- [SliverGridDelegateWithFixedCrossAxisCount]，创建在纵横轴上具有固定数量图块的布局。
- [SliverGridDelegateWithMaxCrossAxisExtent]，创建图块具有最大纵横轴尺寸的布局。
  {@endtemplate}
