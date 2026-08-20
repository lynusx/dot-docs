---
title: debugger
slug: debugger-function
---

```dart
bool debugger({bool when = true, String? message})
```

如果 [when] 为 `true`，则会像在下一条语句处命中断点一样暂停程序。

返回 [when] 的值。部分调试器可能会显示 [message]。

注意：调用此函数后，isolate 会一直暂停，直到调试器继续执行。在 Dart VM 中运行时，无论是否连接了调试器，行为都是一致的。编译为 JavaScript 后，会使用 "debugger" 语句，其行为与该语句完全一致。
