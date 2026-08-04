---
title: UndoManager
slug: UndoManager-class
---

A low-level interface to the system's undo manager.

To receive events from the system undo manager, create an [UndoManagerClient] and set it as the [client] on [UndoManager].

The [setUndoState] method can be used to update the system's undo manager using the `canUndo` and `canRedo` parameters.

When the system undo or redo button is tapped, the current [UndoManagerClient] will receive [UndoManagerClient.handlePlatformUndo] with an [UndoDirection] representing whether the event is "undo" or "redo".

Currently, only iOS has an UndoManagerPlugin implemented on the engine side. On iOS, this can be used to listen to the keyboard undo/redo buttons and the undo/redo gestures.

See also:

- [NSUndoManager](https://developer.apple.com/documentation/foundation/nsundomanager)

## 静态属性

### client
Receive undo and redo events from the system's [UndoManager].

Setting the [client] will cause [UndoManagerClient.handlePlatformUndo] to be called when a system undo or redo is triggered, such as by tapping the undo/redo keyboard buttons or using the 3-finger swipe gestures.

### client
no setter
Return the current [UndoManagerClient].

## 静态方法

### setChannel

```dart
void setChannel(MethodChannel newChannel)
```

Set the [MethodChannel] used to communicate with the system's undo manager.

This is only meant for testing within the Flutter SDK. Changing this will break the ability to set the undo status or receive undo and redo events from the system. This has no effect if asserts are disabled.

### setUndoState

```dart
void setUndoState({bool canUndo = false, bool canRedo = false})
```

Set the current state of the system UndoManager. [canUndo] and [canRedo] control the respective "undo" and "redo" buttons of the system UndoManager.

