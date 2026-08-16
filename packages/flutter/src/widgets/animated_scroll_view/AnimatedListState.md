---
title: AnimatedListState
slug: AnimatedListState-class
---

[AnimatedList] 的 [AnimatedListState]。[AnimatedList] 是一个滚动列表容器，会在插入或移除条目时对其执行动画。

用 [insertItem] 插入条目时，会开始运行一个动画。每当需要该条目的组件时，该动画都会被传给 [AnimatedList.itemBuilder]。

用 [insertAllItems] 插入多个条目时，也会开始运行一个动画。每当需要该条目的组件时，该动画都会被传给 [AnimatedList.itemBuilder]。

若使用 [AnimatedList.separated]，每当需要分隔符的组件时，该动画同样会被传给 `AnimatedList.separatorBuilder`。

用 [removeItem] 移除条目时，其动画会反向播放。被移除条目的动画会传给 [removeItem] 的 builder 参数。若使用 [AnimatedList.separated]，对应分隔符的动画也会传给 [AnimatedList.removedSeparatorBuilder] 参数。

需要根据事件插入或移除条目的应用，可以用全局键引用 [AnimatedList] 的 state：

```dart
// (e.g. in a stateful widget)
GlobalKey<AnimatedListState> listKey = GlobalKey<AnimatedListState>();

// ...

@override
Widget build(BuildContext context) {
  return AnimatedList(
    key: listKey,
    itemBuilder: (BuildContext context, int index, Animation<double> animation) {
      return const Placeholder();
    },
  );
}

// ...

void _updateList() {
  // adds "123" to the AnimatedList
  listKey.currentState!.insertItem(123);
}
```

[AnimatedList] 的条目输入处理程序也可以通过静态方法 [AnimatedList.of] 引用其 [AnimatedListState]。
