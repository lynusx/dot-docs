---
title: DrainChannelCallback
slug: DrainChannelCallback-typedef
---

```dart
@Deprecated(
  'Migrate to ChannelCallback instead. '
  'This feature was deprecated after v3.11.0-20.0.pre.',
)
typedef DrainChannelCallback =
    Future<void> Function(
      ByteData? data,
      PlatformMessageResponseCallback callback,
    )
```

已弃用。请改用 [ChannelCallback]。

[ChannelBuffers.drain] 的 `callback` 参数的签名。

第一个参数是插件发送的数据。

第二个参数是一个闭包，调用时会把消息发回给插件。
