---
title: RawReceivePort
slug: RawReceivePort-class
---

A low-level asynchronous message receiver.

A [RawReceivePort] is low level feature, and is not [Zone] aware. The [handler] will always be invoked in the [Zone.root] zone.

The port cannot be paused. The data-handler must be set before the first message is received, otherwise the message is lost.

Messages can be sent to this port using [sendPort].

## 构造函数

### new

```dart
RawReceivePort([Function? handler, String debugName = ''])
```

Opens a long-lived port for receiving messages.

A [RawReceivePort] is low level and does not work with [Zone]s. It cannot be paused. The data-handler must be set before the first message is received, otherwise the message is lost.

If [handler] is provided, it's set as the [RawReceivePort.handler].

The optional `debugName` parameter can be set to associate a name with this port that can be displayed in tooling.

## 实例属性

### handler

Sets the handler that is invoked for every incoming message.

The handler is invoked in the [Zone.root] zone. If the handler should be invoked in the current zone, do:

```dart import:async
rawPort.handler = Zone.current.bindCallback(actualHandler);
```

The handler must be a function which can accept one argument of the type of the messages sent to this port. This means that if it is known that messages will all be [String]s, a handler of type `void Function(String)` can be used. The function is invoked dynamically with the actual messages, and if this invocation fails, the error becomes a top-level uncaught error in the [Zone.root] zone.

### keepIsolateAlive

Whether this [RawReceivePort] keeps its [Isolate] alive.

By default, receive ports keep the [Isolate] that created them alive until [close] is called. If [keepIsolateAlive] is set to `false`, the isolate may close while the port is still open. The port is closed when the isolate closes, and further messages sent by the [sendPort] are ignored.

### sendPort

no setter
Returns a [SendPort] that sends messages to this raw receive port.

## 实例方法

### close

```dart
void close()
```

Closes the port.

After a call to this method, any incoming message is silently dropped. The [handler] will never be called again.
