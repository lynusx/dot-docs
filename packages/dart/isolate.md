---
title: isolate
slug: isolate-library
---

使用 _Isolate_ 进行并发编程：Isolate 是一种独立的工作单元，类似于线程，但不共享内存，仅通过消息进行通信。

_注意_：目前 `dart:isolate` 库仅受 [Dart Native](https://dart.dev/overview#platform) 平台支持。

要在代码中使用此库：

```dart
import 'dart:isolate';
```

{@category VM}
