---
title: MultiStreamController
slug: MultiStreamController-class
---

由 [Stream.multi] 提供的一种增强型流控制器。

其行为与普通的异步控制器相同，但也允许同步地添加事件。与任何同步事件投递一样，发送方应格外小心，避免在新监听者可能尚未准备好接收事件时投递事件。这通常意味着只在响应其他异步事件时才同步投递事件，因为那正是可能发生异步事件的时机。

## 实例方法

### addErrorSync

```dart
void addErrorSync(Object error, [StackTrace? stackTrace])
```

添加并投递一个错误事件。

像 [addError] 一样添加一个错误，并尝试立即投递。如果之前添加的其他事件仍在等待投递、订阅已暂停，或订阅尚未开始监听，投递可能会被延迟。

### addSync

```dart
void addSync(T value)
```

添加并投递一个事件。

像 [add] 一样添加一个事件，并尝试立即投递。如果之前添加的其他事件仍在等待投递、订阅已暂停，或订阅尚未开始监听，投递可能会被延迟。

### closeSync

```dart
void closeSync()
```

关闭控制器并投递一个完成（done）事件。

像 [close] 一样关闭控制器，并尝试立即投递一个“完成”事件。如果之前添加的其他事件仍在等待投递、订阅已暂停，或订阅尚未开始监听，投递可能会被延迟。如果需要知道“完成”事件是否已被投递，可使用 [done] future，它会在事件投递完成时完成。
