---
title: ReorderableDelayedDragStartListener
slug: ReorderableDelayedDragStartListener-class
---

一个包装组件，通过检测长按事件来识别拖拽操作的开始。一旦识别成功，就会在可重新排序列表中对被包装的条目启动拖拽操作。

另请参阅：

- [ReorderableDragStartListener]：与本组件类似的包装组件，会在指针按下事件之后立即识别拖拽的开始。
- [ReorderableList]：允许用户重新排序其条目的组件列表。
- [SliverReorderableList]：允许用户重新排序其条目的 sliver 列表。
- [ReorderableListView]：允许用户重新排序其条目的 Material Design 列表。

## 构造函数

### new

```dart
const ReorderableDelayedDragStartListener({
  Key? key,
  required Widget child,
  required int index,
  bool enabled,
})
```

为给定的子组件创建一个监听器，在长按事件之后识别拖拽操作。

最常见的用法是用它包装可重新排序列表中的整个列表项。
