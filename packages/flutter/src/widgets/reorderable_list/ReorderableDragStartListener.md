---
title: ReorderableDragStartListener
slug: ReorderableDragStartListener-class
---

A wrapper widget that will recognize the start of a drag on the wrapped widget by a [PointerDownEvent], and immediately initiate dragging the wrapped item to a new location in a reorderable list.

See also:

- [ReorderableDelayedDragStartListener], a similar wrapper that will only recognize the start after a long press event.
- [ReorderableList], a widget list that allows the user to reorder its items.
- [SliverReorderableList], a sliver list that allows the user to reorder its items.
- [ReorderableListView], a Material Design list that allows the user to reorder its items.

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

Creates a listener for a drag immediately following a pointer down event over the given child widget.

This is most commonly used to wrap part of a list item like a drag handle.

## 实例属性

### child
The widget for which the application would like to respond to a tap and drag gesture by starting a reordering drag on a reorderable list.

### enabled
Whether the [child] item can be dragged and moved in the list.

If true, the item can be moved to another location in the list when the user taps on the child. If false, tapping on the child will be ignored.

### index
The index of the associated item that will be dragged in the list.

## 实例方法

### createRecognizer

```dart
MultiDragGestureRecognizer createRecognizer()
```

Provides the gesture recognizer used to indicate the start of a reordering drag operation.

By default this returns an [ImmediateMultiDragGestureRecognizer] but subclasses can use this to customize the drag start gesture.

