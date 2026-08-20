---
title: TimelineStream
slug: TimelineStream-enum
---

可单独启用记录的特定事件集合。

## 枚举值

### api

对 `Dart_*` VM C API 函数的调用。

### compiler

与编译为机器码相关的事件。

### compilerVerbose

关于编译器各阶段的详细计时信息。

### dart

通过 [Timeline] API 创建的事件。

### debugger

与调试器相关的事件。

### embedder

由 `Dart_RecordTimelineEvent` 创建的事件。

### gc

与垃圾回收和/或堆遍历相关的事件。

### isolate

isolate 及 isolate 分组的生命周期事件，例如启动和关闭。

### microtask

表示 `dart:async` 微任务的事件。仅当 VM 以 `--profile-microtasks` 启动时才会向此流填充事件。

### vm

VM 生命周期事件，例如启动和关闭。
