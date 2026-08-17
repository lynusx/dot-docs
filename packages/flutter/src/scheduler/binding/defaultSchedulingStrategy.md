---
title: defaultSchedulingStrategy
slug: defaultSchedulingStrategy-function
---

```dart
bool defaultSchedulingStrategy({
  required int priority,
  required SchedulerBinding scheduler,
})
```

[SchedulerBinding.schedulingStrategy] 的默认 [SchedulingStrategy]。

如果已注册任何帧回调，则只运行 [Priority] 为 [Priority.animation] 或更高的任务；否则运行所有任务。
