---
title: ChannelCallback
slug: ChannelCallback-typedef
---

```dart
typedef ChannelCallback =
    void Function(ByteData? data, PlatformMessageResponseCallback callback)
```

Signature for [ChannelBuffers.setListener]'s `callback` argument.

The first argument is the data sent by the plugin.

The second argument is a closure that, when called, will send messages back to the plugin.

See also:

- [PlatformMessageResponseCallback], the type used for replies.

