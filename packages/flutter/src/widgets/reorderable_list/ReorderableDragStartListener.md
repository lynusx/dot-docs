---
title: ReorderableDragStartListener
slug: ReorderableDragStartListener-class
---

一个包装组件，通过 [PointerDownEvent] 识别被包装组件上的拖拽开始，并立即在可重新排序列表中启动对该条目的拖拽，将其移动到新位置。

另请参阅：

- [ReorderableDelayedDragStartListener]：与本组件类似的包装组件，只会在长按事件之后才识别拖拽的开始。
- [ReorderableList]：允许用户重新排序其条目的组件列表。
- [SliverReorderableList]：允许用户重新排序其条目的 sliver 列表。
- [ReorderableListView]：允许用户重新排序其条目的 Material Design 列表。

## 构造函数

### new

```dart
const ReorderableDragStartListener({
  Key? key,
  required Widget child,
  required int index,
  bool enabled = true,
})
```

为给定的子组件创建一个监听器，在指针按下事件之后立即识别拖拽操作。

最常见的用法是用它包装列表项中的一部分，例如拖拽手柄。

## 实例属性

### child

应用程序希望通过它响应点按和拖拽手势、从而在可重新排序列表中启动重新排序拖拽的组件。

### enabled

[child] 条目是否可以在列表中被拖拽和移动。

如果为 true，用户点按该子组件时可以将条目移动到列表中的另一个位置；如果为 false，点按该子组件将被忽略。

### index

将在列表中被拖拽的关联条目的索引。

## 实例方法

### createRecognizer

```dart
MultiDragGestureRecognizer createRecognizer()
```

提供用于指示重新排序拖拽操作开始的手势识别器。

默认返回一个 [ImmediateMultiDragGestureRecognizer]，但子类可以借此自定义拖拽开始的手势。
