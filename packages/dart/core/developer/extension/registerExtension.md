---
title: registerExtension
slug: registerExtension-function
---

```dart
void registerExtension(String method, ServiceExtensionHandler handler)
```

注册一个 [ServiceExtensionHandler]，它将在此 isolate 中针对 [method] 被调用。**注意**：服务协议扩展必须在每个 isolate 中分别注册。

**注意**：[method] 必须以 'ext.' 开头，且应采用以下结构以避免与其他包冲突：'ext.package.command'。也就是说，紧跟在 'ext.' 前缀之后的应是注册该扩展的包名，随后是另一个句点（'.'），再之后是命令名。例如：'ext.dart.io.getOpenFiles'。

由于服务扩展是特定于 isolate 的，使用扩展的客户端在每次 RPC 调用中都必须包含 'isolateId' 参数。
