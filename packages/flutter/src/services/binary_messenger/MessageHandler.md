---
title: MessageHandler
slug: MessageHandler-typedef
---

```dart
typedef MessageHandler = Future<ByteData?>? Function(ByteData? message)
```

一个函数，接收一条平台消息，并异步返回一个编码后的响应。
