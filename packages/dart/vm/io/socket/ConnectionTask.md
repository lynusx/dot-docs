---
title: ConnectionTask
slug: ConnectionTask-class
---

一次可取消的连接尝试。

由客户端 socket 类型 `S` 上的 `startConnect` 方法返回，`ConnectionTask<S>` 允许取消一次连接主机的尝试。

## 静态方法

### fromSocket

```dart
ConnectionTask<T> fromSocket(
  Future<T> socket,
  void Function() onCancel,
)
```

根据已有的 `Future<Socket>` 创建一个 `ConnectionTask`。

可以使用此方法在 [HttpClient.connectionFactory] 中返回已有的 socket 连接。

例如：

```dart
final clientSocketFuture = Socket.connect(
    serverUri.host, serverUri.port);
final client = HttpClient()
 ..connectionFactory = (uri, proxyHost, proxyPort) {
   return Future.value(
       ConnectionTask.fromSocket(clientSocketFuture, () {}));
final response = await client.getUrl(serverUri);
```

## 实例属性

### socket

一个 `Future`，除非在此 [ConnectionTask] 上调用了 [cancel]，否则它会以 `S.connect()` 本应返回的值完成。

如果调用了 [cancel]，该 Future 会以一个 [SocketException] 错误完成，其错误消息会说明连接尝试已被取消。

## 实例方法

### cancel

```dart
void cancel()
```

取消该连接尝试。

这同时也会导致 [socket] 这个 `Future` 以一个 [SocketException] 错误完成。
