---
title: TaskCallback
slug: TaskCallback-typedef
---

```dart
typedef TaskCallback<T> = FutureOr<T> Function()
```

[SchedulerBinding.scheduleTask] 回调的函数签名。

类型参数 `T` 是任务的返回值类型。如果任务不返回值，可考虑使用 `void`。
