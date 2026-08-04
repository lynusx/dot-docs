---
title: Service
slug: Service-class
---

Access information about the service protocol and control the web server that provides access to the services provided by the Dart VM for debugging and inspecting Dart programs.

## 静态方法

### controlWebServer

```dart
Future<ServiceProtocolInfo> controlWebServer({
  bool enable = false,
  bool? silenceOutput,
})
```

Control the web server that the service protocol is accessed through. [enable] is used as a toggle to enable or disable the web server servicing requests. If [silenceOutput] is provided and is true, the server will not output information to the console.

### getInfo

```dart
Future<ServiceProtocolInfo> getInfo()
```

Get information about the service protocol (version number and Uri to access the service).

### getIsolateID

```dart
String? getIsolateID(Isolate isolate)
```

Returns a [String] token representing the ID of [isolate].

Returns null if the running Dart environment does not support the service protocol.

### getIsolateId

```dart
String? getIsolateId(Isolate isolate)
```

Returns a [String] token representing the ID of [isolate].

Returns null if the running Dart environment does not support the service protocol.

To get the isolate id of the current isolate, pass [Isolate.current] as the [isolate] parameter.

### getObjectId

```dart
String? getObjectId(Object object)
```

Returns a [String] token representing the ID of [object].

Returns null if the running Dart environment does not support the service protocol.

