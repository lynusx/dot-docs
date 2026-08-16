---
title: debugEnhanceBuildTimelineArguments
slug: debugEnhanceBuildTimelineArguments-variable
---

为与 [Widget] 构建相关的 [Timeline] 事件添加调试信息。

此标志只会为调试构建添加 [Timeline] 事件参数。它会为 "BUILD" [Timeline] 事件以及所有 [Widget] 构建 [Timeline] 事件添加额外参数，这些事件正是在 [debugProfileBuildsEnabled] 或 [debugProfileBuildsEnabledUserWidgets] 为 true 时添加的 [Timeline] 事件。添加到追踪参数中的调试信息包括 [Widget] 脏状态相关的统计信息，以及 [Widget] 诊断信息（即 [Widget] 的属性）。

另请参阅：

- [debugProfileBuildsEnabled]，为每个被构建的 [Widget] 添加 [Timeline] 事件。
- [debugProfileBuildsEnabledUserWidgets]，为每个用户创建的被构建 [Widget] 添加 [Timeline] 事件。
- [debugEnhanceLayoutTimelineArguments]，为与 [RenderObject] 布局相关的事件执行类似操作。
- [debugEnhancePaintTimelineArguments]，为与 [RenderObject] 绘制相关的事件执行类似操作。
