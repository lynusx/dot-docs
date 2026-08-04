---
title: UndoManagerClient
slug: UndoManagerClient-mixin
---

An interface to receive events from a native UndoManager.

## 实例属性

### canRedo
no setter
Will be true if there are future values on the stack.

### canUndo
no setter
Will be true if there are past values on the stack.

## 实例方法

### handlePlatformUndo

```dart
void handlePlatformUndo(UndoDirection direction)
```

Requests that the client perform an undo or redo operation.

Currently only used on iOS 9+ when the undo or redo methods are invoked by the platform. For example, when using three-finger swipe gestures, the iPad keyboard, or voice control.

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

