---
title: KeyMessageHandler
slug: KeyMessageHandler-typedef
---

```dart
@Deprecated(
  'No longer supported. Once KeyMessage is removed, will no longer be needed. '
  'This feature was deprecated after v3.18.0-2.0.pre.',
)
typedef KeyMessageHandler = bool Function(KeyMessage message)
```

[KeyEventManager.keyMessageHandler] 的函数签名。

[KeyMessageHandler] 处理一个 [KeyMessage]，并返回该消息是否被视为已处理。已处理的消息不应再传播给其他原生组件。

此消息处理程序签名已被弃用，将来会被移除。目前没有计划提供直接的替代方案，因为一旦 [RawKeyEvent] 及相关 API 被移除，此处理程序类型也将不再需要。
</content>
