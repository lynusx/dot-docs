---
title: PlatformMessageCallback
slug: PlatformMessageCallback-typedef
---

```dart
@Deprecated(
  'Migrate to ChannelBuffers.setListener instead. '
  'This feature was deprecated after v3.11.0-20.0.pre.',
)
typedef PlatformMessageCallback =
    void Function(
      String name,
      ByteData? data,
      PlatformMessageResponseCallback? callback,
    )
```

已弃用。请改用 [ChannelBuffers.setListener]。

[PlatformDispatcher.onPlatformMessage] 的签名。
