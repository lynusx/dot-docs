---
title: debugPrintBeginFrameBanner
slug: debugPrintBeginFrameBanner-variable
---

在每帧开始时打印一条横幅信息。

由引擎触发并由调度器绑定处理的帧，会带有一条给出帧编号和该帧时间戳的横幅信息。

由组件框架主动提前触发的帧（例如调用 [runApp] 时），会显示"warm-up frame"（预热帧）标签，而不是时间戳（此时发送给帧回调的时间戳为上一帧的时间，若是第一帧则为 0:00）。

如果也想在每帧结束时包含一条横幅信息，以区分帧内输出和帧间输出，可同时将 [debugPrintEndFrameBanner] 设为 true。

另请参阅：

- [debugProfilePaintsEnabled]，为绘制过程做类似的事情，但使用时间线视图展示。
- [debugPrintLayouts]，为布局过程做类似的事情，但使用控制台输出展示。
- [WidgetsBinding.drawFrame] 和 [SchedulerBinding.handleBeginFrame] 处的相关讨论。
