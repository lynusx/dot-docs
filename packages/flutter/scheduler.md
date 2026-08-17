---
title: scheduler
slug: scheduler-library
---

Flutter 调度器（Scheduler）库。

使用时导入 `package:flutter/scheduler.dart`。

此库负责调度帧回调，以及按给定优先级调度任务。

此库确保任务只在合适的时机运行。例如，仅当没有动画运行时，才会执行空闲任务。
