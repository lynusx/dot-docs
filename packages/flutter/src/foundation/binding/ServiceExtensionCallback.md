---
title: ServiceExtensionCallback
slug: ServiceExtensionCallback-typedef
---

```dart
typedef ServiceExtensionCallback =
    Future<Map<String, dynamic>> Function(Map<String, String> parameters)
```

服务扩展（service extension）的签名。

返回的映射（map）不得包含键 "type" 或 "method"，因为在该值发送给客户端之前，这两个键会被替换。"type" 键会被设置为字符串 `_extensionType`，用于表明这是服务扩展的返回值；"method" 键会被设置为该方法的完整名称。
