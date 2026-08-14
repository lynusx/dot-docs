---
title: debugPrintStack
slug: debugPrintStack-function
---

```dart
void debugPrintStack({
  StackTrace? stackTrace,
  String? label,
  int? maxFrames,
})
```

使用 [debugPrint] 和 [FlutterError.defaultStackFilter] 将堆栈输出到控制台。

如果 `stackTrace` 参数为 null，则使用 [StackTrace.current] 获取堆栈。

可以提供 `maxFrames` 参数，将堆栈限制为在过滤之前的给定行数。默认情况下会包含所有堆栈行。

如果提供了 `label` 参数，它会被打印在堆栈之前。
