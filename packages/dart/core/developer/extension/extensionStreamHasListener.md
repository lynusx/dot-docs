---
title: extensionStreamHasListener
slug: extensionStreamHasListener-function
---

```dart
bool extensionStreamHasListener()
```

"Extension" 流当前是否至少有一个监听者。

VM service 的客户端可以使用 `listenStream` 方法注册为 extension 流的监听者。只要至少有一个这样的客户端已注册为监听者且尚未再次断开连接，该 extension 流就处于有监听者的状态。

在该流有监听者时调用 [postEvent]，会尝试将该事件投递给所有当前的监听者，不过某个监听者可能会在事件投递前断开连接。在该流没有监听者时调用 [postEvent]，则不会有人收到该事件，此次调用实际上是一次空操作。
