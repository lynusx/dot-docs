---
title: ChannelCallback
slug: ChannelCallback-typedef
---

```dart
typedef ChannelCallback =
    void Function(ByteData? data, PlatformMessageResponseCallback callback)
```

[ChannelBuffers.setListener] 的 `callback` 参数的签名。

第一个参数是插件发送的数据。

第二个参数是一个闭包，调用时会把消息发回给插件。

另请参阅：

- [PlatformMessageResponseCallback]，用于回复的类型。
