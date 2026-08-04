---
title: BasicMessageChannel
slug: BasicMessageChannel-class
---

A named channel for communicating with platform plugins using asynchronous message passing.

Messages are encoded into binary before being sent, and binary messages received are decoded into Dart values. The [MessageCodec] used must be compatible with the one used by the platform plugin. This can be achieved by creating a basic message channel counterpart of this channel on the platform side. The Dart type of messages sent and received is [T], but only the values supported by the specified [MessageCodec] can be used. The use of unsupported values should be considered programming errors, and will result in exceptions being thrown. The null message is supported for all codecs.

The logical identity of the channel is given by its name. Identically named channels will interfere with each other's communication.

All [BasicMessageChannel]s provided by the Flutter framework guarantee FIFO ordering. Applications can assume messages sent via a built-in [BasicMessageChannel] are delivered in the same order as they're sent.

See: <https://flutter.dev/to/platform-channels/>

## 构造函数

### new

```dart
const BasicMessageChannel(
  String name,
  MessageCodec<T> codec, {
  BinaryMessenger? binaryMessenger,
})
```

Creates a [BasicMessageChannel] with the specified [name], [codec] and [binaryMessenger].

The default [ServicesBinding.defaultBinaryMessenger] instance is used if [binaryMessenger] is null.

## 实例属性

### binaryMessenger
no setter
The messenger which sends the bytes for this channel.

On the root isolate or web, this defaults to the [ServicesBinding.defaultBinaryMessenger]. In other contexts the default value is a [BackgroundIsolateBinaryMessenger] from [BackgroundIsolateBinaryMessenger.ensureInitialized].

### codec
The message codec used by this channel, not null.

### name
The logical channel on which communication happens, not null.

## 实例方法

### send

```dart
Future<T?> send(T message)
```

Sends the specified [message] to the platform plugins on this channel.

Returns a [Future] which completes to the received response, which may be null.

### setMessageHandler

```dart
void setMessageHandler(Future<T> Function(T? message)? handler)
```

Sets a callback for receiving messages from the platform plugins on this channel. Messages may be null.

The given callback will replace the currently registered callback for this channel, if any. To remove the handler, pass null as the `handler` argument.

The handler's return value is sent back to the platform plugins as a message reply. It may be null.

