---
title: debugProfileBuildsEnabled
slug: debugProfileBuildsEnabled-variable
---

为每个被构建的 Widget 添加 [Timeline] 事件。

此标志所暴露的耗时信息并不能代表构建的真实开销，因为相对于每个对象的构建耗时而言，添加时间线事件本身的开销相当可观。不过，它可以在时间线中暴露出组件的一些异常行为。

在调试构建中，追踪信息会包含额外内容（例如正在构建的组件的属性）。收集这些数据开销较大，会进一步使这些追踪信息无法代表真实性能。这些数据在 profile 构建中会被省略。

关于 Flutter 性能调试的更多信息，参见 <https://docs.flutter.dev/perf/ui-performance>。

另请参阅：

- [debugPrintRebuildDirtyWidgets]，做类似的事，但把构建信息报告到控制台。
- [debugProfileLayoutsEnabled]，为布局做类似的事，其控制台版本是 [debugPrintLayouts]。
- [debugProfilePaintsEnabled]，为绘制做类似的事。
- [debugProfileBuildsEnabledUserWidgets]，只为用户创建的 [Widget] 构建耗时添加事件，开销更小。
- [debugEnhanceBuildTimelineArguments]，为追踪信息添加与 [Widget] 构建相关的调试信息。
