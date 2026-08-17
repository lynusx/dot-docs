---
title: IsolateNameServer
slug: IsolateNameServer-class
---

一组静态方法，用于在各个 [Isolate] 之间简单地共享 [SendPort]。

所有 isolate 共享一个从名称到端口的全局映射。一个 isolate 可以使用 [registerPortWithName] 用给定名称注册一个 [SendPort]；随后，另一个 isolate 就可以使用 [lookupPortByName] 查找该端口。

要创建 [SendPort]，需先创建一个 [ReceivePort]，再使用 [ReceivePort.sendPort]。

由于多个 isolate 都可能获取到与某个特定 [ReceivePort] 关联的同一个 [SendPort]，构建在此机制之上的协议通常应只包含单条消息。如果需要更复杂的双向通信或多消息通信，建议在这第一条消息中建立一个独立的通信渠道（例如传递一个专用的 [SendPort]）。

## 静态方法

### lookupPortByName

```dart
SendPort? lookupPortByName(String name)
```

查找与给定名称关联的 [SendPort]。

如果该名称不存在则返回 `null`。要先注册该名称，可考虑使用 [registerPortWithName]。

`name` 参数不能为空。

### registerPortWithName

```dart
bool registerPortWithName(SendPort port, String name)
```

用给定名称注册一个 [SendPort]。

如果注册成功则返回 `true`；如果该名称条目已存在则返回 `false`（此时原有的注册保持不变）。要移除某个注册，可考虑使用 [removePortNameMapping]。

一旦某个端口以某个名称注册后，任何 [Isolate] 都可以使用 [lookupPortByName] 获取它。

多个 isolate 应避免尝试用同一个名称注册端口，因为这样做本身就存在竞态条件。

`port` 和 `name` 参数都不能为空。

### removePortNameMapping

```dart
bool removePortNameMapping(String name)
```

根据名称移除一个名称到 [SendPort] 的映射。

如果映射成功移除则返回 `true`；如果该映射不存在则返回 `false`。要添加注册，可考虑使用 [registerPortWithName]。

一般来说，移除端口名称映射本身是一个存在竞态的操作（另一个 isolate 可能恰好在该名称被移除之前获取到它，因此即便映射已被移除，仍能通过该端口通信）。

`name` 参数不能为空。
