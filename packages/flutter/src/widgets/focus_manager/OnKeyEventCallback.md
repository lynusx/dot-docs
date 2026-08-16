---
title: OnKeyEventCallback
slug: OnKeyEventCallback-typedef
---

```dart
typedef OnKeyEventCallback = KeyEventResult Function(KeyEvent event)
```

[FocusManager.addEarlyKeyEventHandler] 和 [FocusManager.addLateKeyEventHandler] 使用的回调签名。

`event` 参数是被发送给该回调进行处理的 [KeyEvent]。

返回的 [KeyEventResult] 表示该事件是否会继续传播。如果返回值是 [KeyEventResult.handled] 或 [KeyEventResult.skipRemainingHandlers]，该事件就不会继续传播。
