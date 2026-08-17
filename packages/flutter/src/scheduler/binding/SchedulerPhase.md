---
title: SchedulerPhase
slug: SchedulerPhase-enum
---

[SchedulerBinding] 在 [SchedulerBinding.handleBeginFrame] 过程中经历的各个阶段。

此值由 [SchedulerBinding.schedulerPhase] 暴露出来。

此枚举的取值顺序与各阶段发生的先后顺序一致，因此可以比较它们相对的索引值。

另请参阅：

- [WidgetsBinding.drawFrame]，驱动构建与渲染管线生成一帧的方法。

## 枚举值

### idle

当前没有帧正在处理。此时可能正在执行任务（由 [SchedulerBinding.scheduleTask] 调度）、微任务（由 [scheduleMicrotask] 调度）、[Timer] 回调、事件处理器（例如来自用户输入）以及其他回调（例如来自 [Future]、[Stream] 等）。

### transientCallbacks

瞬态回调（由 [SchedulerBinding.scheduleFrameCallback] 调度）正在执行。

通常，这些回调负责将对象更新到新的动画状态。

参见 [SchedulerBinding.handleBeginFrame]。

### midFrameMicrotasks

瞬态回调处理期间调度的微任务正在执行。

例如，这可能包括在 [transientCallbacks] 阶段被解析的 future 所触发的回调。

### persistentCallbacks

持久回调（由 [SchedulerBinding.addPersistentFrameCallback] 调度）正在执行。

通常，这是构建/布局/绘制管线。参见 [WidgetsBinding.drawFrame] 和 [SchedulerBinding.handleDrawFrame]。

### postFrameCallbacks

帧后回调（由 [SchedulerBinding.addPostFrameCallback] 调度）正在执行。

通常，这些回调负责清理工作以及为下一帧调度任务。

参见 [SchedulerBinding.handleDrawFrame]。
