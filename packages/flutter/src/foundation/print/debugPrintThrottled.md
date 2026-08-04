---
title: debugPrintThrottled
slug: debugPrintThrottled-function
---

```dart
void debugPrintThrottled(String? message, {int? wrapWidth})
```

Implementation of [debugPrint] that throttles messages.

This avoids dropping messages on platforms that rate-limit their logging (for example, Android).

If `wrapWidth` is not null, the message is wrapped using [debugWordWrap].

