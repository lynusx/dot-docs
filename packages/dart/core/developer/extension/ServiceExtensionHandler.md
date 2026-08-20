---
title: ServiceExtensionHandler
slug: ServiceExtensionHandler-typedef
---

```dart
typedef Future<ServiceExtensionResponse> ServiceExtensionHandler(
  String method,
  Map<String, String> parameters,
)
```

服务协议扩展处理器。通过 [registerExtension] 注册。

必须以一个 [ServiceExtensionResponse] 完成。[method] 是服务协议请求的方法名，[parameters] 是保存该服务协议请求参数的映射。

**注意**：所有参数名和参数值都以字符串形式编码。
