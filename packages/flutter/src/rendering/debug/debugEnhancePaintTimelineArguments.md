---
title: debugEnhancePaintTimelineArguments
slug: debugEnhancePaintTimelineArguments-variable
---

为与 [RenderObject] 绘制相关的 [Timeline] 事件添加调试信息。

此标志只会为调试构建（debug build）添加 [Timeline] 事件参数。额外的参数会被添加到 "PAINT" 时间线事件，以及所有 [RenderObject] 绘制的 [Timeline] 事件中——这些正是 [debugProfilePaintsEnabled] 为 true 时所添加的 [Timeline] 事件。添加到追踪参数中的调试信息包括 [RenderObject] 脏状态相关的统计信息，以及 [RenderObject] 的诊断信息（即 [RenderObject] 的属性）。

另请参阅：

- [debugProfilePaintsEnabled]，为每次 [RenderObject] 绘制添加 [Timeline] 事件。
- [debugEnhanceLayoutTimelineArguments]，对与 [RenderObject] 布局相关的事件执行类似操作。
- [debugEnhanceBuildTimelineArguments]，对与 [Widget] 构建相关的事件执行类似操作。
