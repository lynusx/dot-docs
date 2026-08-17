---
title: KeyDataCallback
slug: KeyDataCallback-typedef
---

```dart
typedef KeyDataCallback = bool Function(KeyData data)
```

[PlatformDispatcher.onKeyData] 的签名。

如果该按键事件已被框架处理、不应再继续传播，此回调应返回 `true`。
