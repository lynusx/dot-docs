---
title: UndoManager
slug: UndoManager-class
---

面向系统撤销管理器（undo manager）的一个底层接口。

要接收来自系统撤销管理器的事件，需创建一个 [UndoManagerClient]，并将其设为 [UndoManager] 上的 [client]。

可以使用 [setUndoState] 方法，通过 `canUndo` 和 `canRedo` 参数来更新系统撤销管理器的状态。

当点按系统的撤销或重做按钮时，当前的 [UndoManagerClient] 会收到 [UndoManagerClient.handlePlatformUndo] 调用，其中带有一个表示该事件是“撤销”还是“重做”的 [UndoDirection]。

目前，只有 iOS 在引擎侧实现了 UndoManagerPlugin。在 iOS 上，此接口可用于监听键盘上的撤销/重做按钮以及撤销/重做手势。

另请参阅：

- [NSUndoManager](https://developer.apple.com/documentation/foundation/nsundomanager)

## 静态属性

### client

接收来自系统 [UndoManager] 的撤销和重做事件。

设置 [client] 后，当系统触发撤销或重做时（例如通过点按键盘上的撤销/重做按钮，或使用三指滑动手势），会调用 [UndoManagerClient.handlePlatformUndo]。

### client

无设置器（setter）
返回当前的 [UndoManagerClient]。

## 静态方法

### setChannel

```dart
void setChannel(MethodChannel newChannel)
```

设置用于与系统撤销管理器通信的 [MethodChannel]。

此方法仅用于 Flutter SDK 内部测试。更改此设置会破坏设置撤销状态或接收系统撤销、重做事件的能力。如果断言被禁用，此方法无效。

### setUndoState

```dart
void setUndoState({bool canUndo = false, bool canRedo = false})
```

设置系统 UndoManager 的当前状态。[canUndo] 和 [canRedo] 分别控制系统 UndoManager 的“撤销”和“重做”按钮。
