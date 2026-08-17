---
title: UndoManagerClient
slug: UndoManagerClient-mixin
---

用于接收来自原生 UndoManager 事件的接口。

## 实例属性

### canRedo

无设置器（setter）
如果栈中存在未来值，则为 true。

### canUndo

无设置器（setter）
如果栈中存在过去值，则为 true。

## 实例方法

### handlePlatformUndo

```dart
void handlePlatformUndo(UndoDirection direction)
```

请求客户端执行撤销或重做操作。

目前仅在 iOS 9+ 上、平台调用撤销或重做方法时使用。例如，当使用三指滑动手势、iPad 键盘或语音控制时。

### redo

```dart
void redo()
```

将栈中的值更新为下一个值。

### undo

```dart
void undo()
```

将栈中的值还原为上一个值。
