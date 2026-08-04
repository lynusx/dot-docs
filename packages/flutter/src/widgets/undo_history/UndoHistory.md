---
title: UndoHistory
slug: UndoHistory-class
---

Provides undo/redo capabilities for a [ValueNotifier].

Listens to [value] and saves relevant values for undoing/redoing. The cadence at which values are saved is a best approximation of the native behaviors of a number of hardware keyboard on Flutter's desktop platforms, as there are subtle differences between each of the platforms.

Listens to keyboard undo/redo shortcuts and calls [onTriggered] when a shortcut is triggered that would affect the state of the [value].

The [child] must manage focus on the [focusNode]. For example, using a [TextField] or [Focus] widget.

## 构造函数

### new

```dart
const UndoHistory({
  Key? key,
  bool Function(T? oldValue, T newValue)? shouldChangeUndoStack,
  required ValueNotifier<T> value,
  required void Function(T value) onTriggered,
  required FocusNode focusNode,
  T Function(T value)? undoStackModifier,
  UndoHistoryController? controller,
  required Widget child,
})
```

Creates an instance of [UndoHistory].

## 实例属性

### child
The child widget of [UndoHistory].

### controller
{@template flutter.widgets.undoHistory.controller}
Controls the undo state.

If null, this widget will create its own [UndoHistoryController].
{@endtemplate}

### focusNode
The [FocusNode] that will be used to listen for focus to set the initial undo state for the element.

### onTriggered
Called when an undo or redo causes a state change.

If the state would still be the same before and after the undo/redo, this will not be called. For example, receiving a redo when there is nothing to redo will not call this method.

Changes to the [value] while this method is running will not be recorded on the undo stack. For example, a [TextInputFormatter] may change the value from what was on the undo stack, but this new value will not be recorded, as that would wipe out the redo history.

### shouldChangeUndoStack
Called when checking whether a value change should be pushed onto the undo stack.

### undoStackModifier
Called right before a new entry is pushed to the undo stack.

The value returned from this method will be pushed to the stack instead of the original value.

If null then the original value will always be pushed to the stack.

### value
The value to track over time.

