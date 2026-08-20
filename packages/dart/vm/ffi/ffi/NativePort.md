---
title: NativePort
slug: NativePort-extension
---

用于从 [SendPort] 获取原生 `Dart_Port` 的扩展。

## 实例属性

### nativePort

无设置器
此 [SendPort] 对应的原生端口。

返回的原生端口可供例如 C 代码通过 `Dart_PostCObject()` 向所连接的 [ReceivePort] 发送消息——参见 `dart_native_api.h`。

仅支持来自平台类 [ReceivePort] 和 [RawReceivePort] 的发送端口，不支持用户自定义的 [SendPort] 实现。
