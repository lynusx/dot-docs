---
title: EventChannel
slug: EventChannel-class
---

A named channel for communicating with platform plugins using event streams.

Stream setup requests are encoded into binary before being sent, and binary events and errors received are decoded into Dart values. The [MethodCodec] used must be compatible with the one used by the platform plugin. This can be achieved by creating an [EventChannel] counterpart of this channel on the platform side. The Dart type of events sent and received is `dynamic`, but only values supported by the specified [MethodCodec] can be used.

The logical identity of the channel is given by its name. Identically named channels will interfere with each other's communication.

See: <https://flutter.dev/to/platform-channels/>

## 构造函数

### new

```dart
const EventChannel(
  String name, [
  MethodCodec codec = const StandardMethodCodec(),
  BinaryMessenger? binaryMessenger,
])
```

Creates an [EventChannel] with the specified [name].

The [codec] used will be [StandardMethodCodec], unless otherwise specified.

Neither [name] nor [codec] may be null. The default [ServicesBinding.defaultBinaryMessenger] instance is used if [binaryMessenger] is null.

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

### receiveBroadcastStream

```dart
Stream<dynamic> receiveBroadcastStream([dynamic arguments])
```

Sets up a broadcast stream for receiving events on this channel.

Returns a broadcast [Stream] which emits events to listeners as follows:

- a decoded data event (possibly null) for each successful event received from the platform plugin;
- an error event containing a [PlatformException] for each error event received from the platform plugin.

Errors occurring during stream activation or deactivation are reported through the [FlutterError] facility. Stream activation happens only when stream listener count changes from 0 to 1. Stream deactivation happens only when stream listener count changes from 1 to 0.

