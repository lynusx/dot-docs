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

Dump the stack to the console using [debugPrint] and [FlutterError.defaultStackFilter].

If the `stackTrace` parameter is null, the [StackTrace.current] is used to obtain the stack.

The `maxFrames` argument can be given to limit the stack to the given number of lines before filtering is applied. By default, all stack lines are included.

The `label` argument, if present, will be printed before the stack.

