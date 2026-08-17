---
title: debugPrintScheduleFrameStacks
slug: debugPrintScheduleFrameStacks-variable
---

记录导致帧被调度的调用堆栈。

每当 [SchedulerBinding.scheduleFrame] 调度一帧时都会触发此记录。触发原因有多种，例如启动了 [Ticker] 或 [AnimationController]、调用了 [RenderObject.markNeedsLayout]，或者调用了 [State.setState]。

如需专门获取组件被调度构建时的堆栈，请参阅 [debugPrintScheduleBuildForStacks]。
