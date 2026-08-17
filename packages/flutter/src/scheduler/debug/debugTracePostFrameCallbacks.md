---
title: debugTracePostFrameCallbacks
slug: debugTracePostFrameCallbacks-variable
---

为帧后回调记录时间线追踪事件。

当此标志设为 false（默认值）时，开发者时间线会记录帧后回调运行的时间段，但不会告诉你这段时间具体消耗在了哪些回调上：

![](https://flutter.github.io/assets-for-api-docs/assets/scheduler/debug_trace_post_frame_callbacks_off.png)

当此标志设为 true 时，会为每个运行的帧后回调分别记录时间线事件，如下所示：

![](https://flutter.github.io/assets-for-api-docs/assets/scheduler/debug_trace_post_frame_callbacks_on.png)
