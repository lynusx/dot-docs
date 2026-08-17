---
title: runOnPlatformThread
slug: runOnPlatformThread-function
---

```dart
Future<R> runOnPlatformThread(FutureOr<R> Function() computation)
```

在平台线程上运行 [computation] 并返回结果。

此方法可能会在一个单独的 isolate 上运行该计算。该 isolate 会在后续的 [runOnPlatformThread] 调用中被复用，这意味着全局状态会在多次调用之间保留在该 isolate 中。

[computation] 及其捕获的任何状态都可能被发送到该 isolate。关于哪些类型可以被发送，参阅 [SendPort.send]。

如果 [computation] 是异步的（返回一个 `Future<R>`），则会在新的 isolate 中等待该 future，完成整个异步计算之后再返回结果。

如果 [computation] 抛出异常，此函数返回的 `Future` 会以该错误结束。

[computation] 函数及其结果（或错误）必须能够在 isolate 之间发送。无法发送的对象包括已打开的文件和 socket（详情参阅 [SendPort.send]）。

此方法只能从主 isolate 调用。

此 API 目前是实验性的。
