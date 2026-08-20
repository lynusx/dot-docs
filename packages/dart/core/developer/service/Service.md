---
title: Service
slug: Service-class
---

访问关于服务协议的信息，并控制用于提供 Dart VM 调试和检查 Dart 程序相关服务的 Web 服务器。

## 静态方法

### controlWebServer

```dart
Future<ServiceProtocolInfo> controlWebServer({
  bool enable = false,
  bool? silenceOutput,
})
```

控制访问服务协议所使用的 Web 服务器。[enable] 用作开关，用于启用或禁用该 Web 服务器对请求的处理。如果提供了 [silenceOutput] 且其值为 `true`，服务器将不会向控制台输出信息。

### getInfo

```dart
Future<ServiceProtocolInfo> getInfo()
```

获取关于服务协议的信息（版本号以及用于访问该服务的 Uri）。

### getIsolateID

```dart
String? getIsolateID(Isolate isolate)
```

返回一个表示 [isolate] ID 的 [String] 令牌。

如果当前运行的 Dart 环境不支持服务协议，则返回 `null`。

### getIsolateId

```dart
String? getIsolateId(Isolate isolate)
```

返回一个表示 [isolate] ID 的 [String] 令牌。

如果当前运行的 Dart 环境不支持服务协议，则返回 `null`。

要获取当前 isolate 的 isolate ID，将 [Isolate.current] 作为 [isolate] 参数传入即可。

### getObjectId

```dart
String? getObjectId(Object object)
```

返回一个表示 [object] ID 的 [String] 令牌。

如果当前运行的 Dart 环境不支持服务协议，则返回 `null`。
