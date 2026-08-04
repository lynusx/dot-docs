---
title: ReorderableListState
slug: ReorderableListState-class
---

The state for a list that allows the user to interactively reorder the list items.

An app that needs to start a new item drag or cancel an existing one can refer to the [ReorderableList]'s state with a global key:

```dart
GlobalKey<ReorderableListState> listKey = GlobalKey<ReorderableListState>();
// ...
Widget build(BuildContext context) {
  return ReorderableList(
    key: listKey,
    itemBuilder: (BuildContext context, int index) => const SizedBox(height: 10.0),
    itemCount: 5,
    onReorderItem: (int oldIndex, int newIndex) {
       // ...
    },
  );
}
// ...
listKey.currentState!.cancelReorder();
```

## 实例方法

### cancelReorder

```dart
void cancelReorder()
```

Cancel any item drag in progress.

This should be called before any major changes to the item list occur so that any item drags will not get confused by changes to the underlying list.

If no drag is active, this will do nothing.

### startItemDragReorder

```dart
void startItemDragReorder({
  required int index,
  required PointerDownEvent event,
  required MultiDragGestureRecognizer recognizer,
})
```

Initiate the dragging of the item at [index] that was started with the pointer down [event].

The given [recognizer] will be used to recognize and start the drag item tracking and lead to either an item reorder, or a canceled drag. The list will take ownership of the returned recognizer and will dispose it when it is no longer needed.

Most applications will not use this directly, but will wrap the item (or part of the item, like a drag handle) in either a [ReorderableDragStartListener] or [ReorderableDelayedDragStartListener] which call this for the application.

