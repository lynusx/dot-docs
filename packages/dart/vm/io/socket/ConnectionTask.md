---
title: ConnectionTask
slug: ConnectionTask-class
---

A cancelable connection attempt.

Returned by the `startConnect` methods on client-side socket types `S`, `ConnectionTask<S>` allows canceling an attempt to connect to a host.

## 静态方法

### fromSocket

```dart
ConnectionTask<T> fromSocket(
  Future<T> socket,
  void Function() onCancel,
)
```

Create a `ConnectionTask` from an existing `Future<Socket>`.

You can use this method to return existing socket connections in [HttpClient.connectionFactory].

For example:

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

A `Future` that completes with value that `S.connect()` would return unless [cancel] is called on this [ConnectionTask].

If [cancel] is called, the future completes with a [SocketException] error whose message indicates that the connection attempt was cancelled.

## 实例方法

### cancel

```dart
void cancel()
```

Cancels the connection attempt.

This also causes the [socket] `Future` to complete with a [SocketException] error.
