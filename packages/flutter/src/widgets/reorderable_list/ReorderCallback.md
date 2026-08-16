---
title: ReorderCallback
slug: ReorderCallback-typedef
---

```dart
typedef ReorderCallback = void Function(int oldIndex, int newIndex)
```

[ReorderableList] 用来报告列表项已移动到列表中新位置的回调。

具体实现应当移除位于 [oldIndex] 的对应列表项，并将其重新插入到 [newIndex] 处。

{@youtube 560 315 https://www.youtube.com/watch?v=3fB1mxOsqJE}

{@tool snippet}

```dart
final List<MyDataObject> backingList = <MyDataObject>[/* ... */];

void handleReorderItem(int oldIndex, int newIndex) {
  final MyDataObject element = backingList.removeAt(oldIndex);
  backingList.insert(newIndex, element);
}
```

{@end-tool}

另请参阅：

- [ReorderableList]：允许用户重新排序其条目的组件列表。
- [SliverReorderableList]：允许用户重新排序其条目的 sliver 列表。
- [ReorderableListView]：允许用户重新排序其条目的 Material Design 列表。
