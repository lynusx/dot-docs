---
title: DebugPrintCallback
slug: DebugPrintCallback-typedef
---

```dart
typedef DebugPrintCallback = void Function(String? message, {int? wrapWidth})
```

[debugPrint] 实现的函数签名。

如果提供了 [wrapWidth]，[message] 的每一行都会按该宽度进行自动换行。（各行可通过换行符分隔，如 `'\n'`。）

默认情况下，此函数会非常粗略地尝试限制消息发送的速率，以避免在 Android 上出现数据丢失。这意味着，交错调用此函数（无论是直接调用，还是通过例如 [debugDumpRenderTree] 或 [debugDumpApp] 间接调用）与调用 Dart 的 [print] 方法，可能会导致日志中的消息顺序错乱。

可以通过将 [debugPrint] 变量设置为符合 [DebugPrintCallback] 签名的新实现来替换此函数的实现。例如，flutter_test 就是这样做的。

默认值为 [debugPrintThrottled]。如果需要行为相同但不限速的版本，请使用 [debugPrintSynchronously]。
