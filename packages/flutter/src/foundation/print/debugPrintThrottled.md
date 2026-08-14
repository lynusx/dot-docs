---
title: debugPrintThrottled
slug: debugPrintThrottled-function
---

```dart
void debugPrintThrottled(String? message, {int? wrapWidth})
```

[debugPrint] 的实现，会对消息进行限速。

这样可以避免在对日志速率有限制的平台（例如 Android）上丢失消息。

如果 `wrapWidth` 不为 `null`，消息会使用 [debugWordWrap] 进行换行。
