---
title: SliverReorderableListState
slug: SliverReorderableListState-class
---

允许用户以交互方式重新排序列表项的 sliver 列表状态。

需要开始新的条目拖拽或取消现有拖拽的应用程序，可以用全局键引用 [SliverReorderableList] 的状态：

```dart
// (e.g. in a stateful widget)
GlobalKey<SliverReorderableListState> listKey = GlobalKey<SliverReorderableListState>();

// ...

@override
Widget build(BuildContext context) {
  return SliverReorderableList(
    key: listKey,
    itemBuilder: (BuildContext context, int index) => const SizedBox(height: 10.0),
    itemCount: 5,
    onReorderItem: (int oldIndex, int newIndex) {
       // ...
    },
  );
}

// ...

void _stop() {
  listKey.currentState!.cancelReorder();
}
```

[ReorderableDragStartListener] 和 [ReorderableDelayedDragStartListener] 通过静态方法 [SliverReorderableList.of] 引用它们所属的 [SliverReorderableList]。

## 实例方法

### cancelReorder

```dart
void cancelReorder()
```

取消任何正在进行的条目拖拽。

在对条目列表进行任何重大更改之前应当先调用此方法，以避免正在进行的条目拖拽因底层列表的更改而出现混乱。

如果有拖拽操作正在进行，此方法会立即将列表重置回拖拽开始前的状态。

如果没有正在进行的拖拽，此方法不会执行任何操作。

### startItemDragReorder

```dart
void startItemDragReorder({
  required int index,
  required PointerDownEvent event,
  required MultiDragGestureRecognizer recognizer,
})
```

启动对位于 [index] 处的条目的拖拽，该拖拽由指针按下的 [event] 触发。

给定的 [recognizer] 将用于识别并开始拖拽条目的跟踪，最终导致条目重新排序或拖拽被取消。

大多数应用程序不会直接使用此方法，而是会用 [ReorderableDragStartListener] 或 [ReorderableDelayedDragStartListener] 包装条目（或条目的一部分，例如拖拽手柄），它们在检测到触发拖拽开始的手势时会调用此方法。
