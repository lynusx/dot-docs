---
title: RawKeyEventHandler
slug: RawKeyEventHandler-typedef
---

```dart
@Deprecated(
  'Use KeyEventCallback instead. '
  'This feature was deprecated after v3.18.0-2.0.pre.',
)
typedef RawKeyEventHandler = bool Function(RawKeyEvent event)
```

[RawKeyboard.keyEventHandler] 使用的回调类型，用于把按键事件发送给一个处理器，由该处理器判定按键是否已被处理。

此类型定义已废弃，即将被移除。请改用 [KeyEventCallback]。

如果按键已被处理，该处理器应返回 true；如果未被处理，则返回 false。不得返回 null。

