---
title: ErrorCallback
slug: ErrorCallback-typedef
---

```dart
typedef ErrorCallback = bool Function(Object exception, StackTrace stackTrace)
```

[PlatformDispatcher.onError] 的签名。

如果此方法返回 `false`，引擎可能会使用某种后备方式来提供该错误的信息。

调用此方法后，进程或 VM 可能会终止。某些严重的未处理错误（例如 Dart 编译错误或导致进程终止的错误）甚至可能无法调用此方法。
