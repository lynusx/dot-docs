---
title: stderr
slug: stderr-function
---

```dart
Stdout stderr()
```

本程序写入错误信息的标准输出流。

`addError` API 继承自 `StreamSink`，调用它将产生一个未处理的异步错误，除非在 `done` 上设置了错误处理器。
