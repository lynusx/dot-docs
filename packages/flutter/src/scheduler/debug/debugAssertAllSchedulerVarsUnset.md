---
title: debugAssertAllSchedulerVarsUnset
slug: debugAssertAllSchedulerVarsUnset-function
---

```dart
bool debugAssertAllSchedulerVarsUnset(String reason)
```

如果调度器（scheduler）库中的调试变量均未被修改，则返回 true。

测试框架使用此函数来确保调试变量没有被意外修改。

完整列表参见 [scheduler 库](scheduler/scheduler-library.html)。
