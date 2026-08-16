---
title: RegisterServiceExtensionCallback
slug: RegisterServiceExtensionCallback-typedef
---

```dart
typedef RegisterServiceExtensionCallback =
    void Function({
      required String name,
      required ServiceExtensionCallback callback,
    })
```

用于以给定的 `name` 注册服务扩展 `callback` 的方法的签名。

用作 [WidgetInspectorService.initServiceExtensions] 的参数。[BindingBase.registerServiceExtension] 实现了此签名。
