---
title: ComputeImpl
slug: ComputeImpl-typedef
---

```dart
typedef ComputeImpl =
    Future<R> Function<M, R>(
      ComputeCallback<M, R> callback,
      M message, {
      String? debugLabel,
    })
```

[compute] 的函数签名：该函数会创建一个 Isolate，在其中运行 `callback`，向其传入 `message`，并（最终）返回 `callback` 的返回值。
