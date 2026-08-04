---
title: UndoHistoryController
slug: UndoHistoryController-class
---

A controller for the undo history, for example for an editable text field.

Whenever a change happens to the underlying value that the [UndoHistory] widget tracks, that widget updates the [value] and the controller notifies it's listeners. Listeners can then read the canUndo and canRedo properties of the value to discover whether [undo] or [redo] are possible.

The controller also has [undo] and [redo] methods to modify the undo history.

{@tool dartpad}
This example creates a [TextField] with an [UndoHistoryController] which provides undo and redo buttons.

** See code in examples/api/lib/widgets/undo_history/undo_history_controller.0.dart **
{@end-tool}

See also:

- [EditableText], which uses the [UndoHistory] widget and allows control of the underlying history using an [UndoHistoryController].

## 构造函数

### new

```dart
UndoHistoryController({UndoHistoryValue? value})
```

Creates a controller for an [UndoHistory] widget.

## 实例属性

### onRedo
Notifies listeners that [redo] has been called.

### onUndo
Notifies listeners that [undo] has been called.

## 实例方法

### redo

```dart
void redo()
```

Updates the value on the stack to the next value.

### undo

```dart
void undo()
```

Reverts the value on the stack to the previous value.

