---
title: SliverAnimatedGridState
slug: SliverAnimatedGridState-class
---

[SliverAnimatedGrid] 的 state，在插入或移除条目时对其执行动画。

用 [insertItem] 插入条目时，会开始运行一个动画。每当需要该条目的组件时，该动画都会被传给 [SliverAnimatedGrid.itemBuilder]。

用 [removeItem] 移除条目时，其动画会反向播放。被移除条目的动画会传给 [removeItem] 的 builder 参数。

需要根据事件插入或移除条目的应用，可以用全局键引用 [SliverAnimatedGrid] 的 state：

```dart
// (e.g. in a stateful widget)
GlobalKey<AnimatedGridState> gridKey = GlobalKey<AnimatedGridState>();

// ...

@override
Widget build(BuildContext context) {
  return AnimatedGrid(
    key: gridKey,
    itemBuilder: (BuildContext context, int index, Animation<double> animation) {
      return const Placeholder();
    },
    gridDelegate: const SliverGridDelegateWithMaxCrossAxisExtent(maxCrossAxisExtent: 100.0),
  );
}

// ...

void _updateGrid() {
  // adds "123" to the AnimatedGrid
  gridKey.currentState!.insertItem(123);
}
```

[SliverAnimatedGrid] 的条目输入处理程序也可以通过静态方法 [SliverAnimatedGrid.of] 引用其 [SliverAnimatedGridState]。
