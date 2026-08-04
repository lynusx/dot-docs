---
title: ReceivePort
slug: ReceivePort-class
---

Together with [SendPort], the only means of communication between isolates.

[ReceivePort]s have a `sendPort` getter which returns a [SendPort]. Any message that is sent through this [SendPort] is delivered to the [ReceivePort] it has been created from. There, the message is dispatched to the `ReceivePort`'s listener.

A [ReceivePort] is a non-broadcast stream. This means that it buffers incoming messages until a listener is registered. Only one listener can receive messages. See [Stream.asBroadcastStream] for transforming the port to a broadcast stream.

A [ReceivePort] may have many [SendPort]s.

## 构造函数

### new

```dart
ReceivePort([String debugName = ''])
```

Opens a long-lived port for receiving messages.

A [ReceivePort] is a non-broadcast stream. This means that it buffers incoming messages until a listener is registered. Only one listener can receive messages. See [Stream.asBroadcastStream] for transforming the port to a broadcast stream.

The optional `debugName` parameter can be set to associate a name with this port that can be displayed in tooling.

A receive port is closed by canceling its subscription.

### fromRawReceivePort

```dart
ReceivePort.fromRawReceivePort(RawReceivePort rawPort)
```

Creates a [ReceivePort] from a [RawReceivePort].

The handler of the given [rawPort] is overwritten during the construction of the result.

## 实例属性

### sendPort
no setter
A [SendPort] which sends messages to this receive port.

## 实例方法

### close

```dart
void close()
```

Closes the receive port.

No further events will be received by the receive port, or emitted as stream events.

If [listen] has been called and the [StreamSubscription] has not been canceled yet, the subscription will be closed with a "done" event.

If the stream has already been canceled this method has no effect.

### listen

```dart
StreamSubscription<dynamic> listen(
  void onData(message)?, {
  Function? onError,
  void onDone()?,
  bool? cancelOnError,
})
```

Listen for events from [Stream].

See [Stream.listen].

Note that [onError] and [cancelOnError] are ignored since a [ReceivePort] will never receive an error.

The [onDone] handler will be called when the stream closes. The stream closes when [close] is called.

