---
title: SchedulingStrategy
slug: SchedulingStrategy-typedef
---

```dart
typedef SchedulingStrategy =
    bool Function({required int priority, required SchedulerBinding scheduler})
```

[SchedulerBinding.schedulingStrategy] 回调的函数签名。每当系统需要判断给定优先级的任务是否需要运行时，就会调用此回调。

如果此时应执行给定优先级的任务，则返回 true，否则返回 false。

另请参阅：

- [defaultSchedulingStrategy]，[SchedulerBinding.schedulingStrategy] 的默认 [SchedulingStrategy]。
