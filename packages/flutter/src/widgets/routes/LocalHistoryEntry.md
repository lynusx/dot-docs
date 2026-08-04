---
title: LocalHistoryEntry
slug: LocalHistoryEntry-class
---

An entry in the history of a [LocalHistoryRoute].

A [LocalHistoryEntry] represents a "mini" navigation state within a route. It allows widgets or UI components to handle the back button or pop operations locally without affecting the main navigator stack.

It is typically used for widgets such as dialogs, bottom sheets, or inline expandable panels that can be dismissed independently of the surrounding route.

When a local history entry is removed (e.g., via the back button), the [onRemove] callback is called first. Only after all local history entries have been removed will the route itself be popped.

{@tool sample}
This sample demonstrates how to use a [LocalHistoryEntry] to show a panel that can be dismissed with the back button.

** See code in examples/api/lib/widgets/routes/local_history_entry.0.dart **
{@end-tool}

See also:

- [LocalHistoryRoute], which manages a stack of local history entries.
- [ModalRoute.addLocalHistoryEntry], which adds an entry to a route.
- [showModalBottomSheet], which internally uses local history entries to handle back button behavior.

## 构造函数

### new

```dart
LocalHistoryEntry({
  VoidCallback? onRemove,
  bool impliesAppBarDismissal = true,
})
```

Creates an entry in the history of a [LocalHistoryRoute].

The [impliesAppBarDismissal] defaults to true if not provided.

## 实例属性

### impliesAppBarDismissal
Whether an [AppBar] in the route this entry belongs to should automatically add a back button or close button.

Defaults to true.

### onRemove
Called when this entry is removed from the history of its associated [LocalHistoryRoute].

## 实例方法

### remove

```dart
void remove()
```

Remove this entry from the history of its associated [LocalHistoryRoute].

