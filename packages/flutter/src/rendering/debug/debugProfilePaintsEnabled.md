---
title: debugProfilePaintsEnabled
slug: debugProfilePaintsEnabled-variable
---

为每个被绘制的 [RenderObject] 添加 [Timeline] 事件。

此标志所暴露的时间信息并不能代表实际的绘制情况，因为添加时间线事件本身的开销相对于每个对象的绘制耗时而言是相当可观的。不过，它可以在时间线中揭示出意料之外的绘制行为。

在调试构建（debug build）中，追踪信息里会包含额外的信息（例如正在被绘制的渲染对象的属性）。收集这些数据的开销较大，还会进一步使这些追踪结果无法代表实际性能。在性能分析构建（profile build）中会省略这些数据。

关于 Flutter 性能调试的更多信息，请参阅 <https://docs.flutter.dev/perf/ui-performance>。

另请参阅：

- [debugProfileBuildsEnabled]，为正在重建的组件执行类似操作，其控制台版本为 [debugPrintRebuildDirtyWidgets]。
- [debugProfileLayoutsEnabled]，为布局执行类似操作，其控制台版本为 [debugPrintLayouts]。
- [RendererBinding.drawFrame] 处的相关讨论。
- [RepaintBoundary]，可用于在未变化区域被过度重绘时约束重绘范围。
- [debugEnhancePaintTimelineArguments]，用与 [RenderObject] 绘制相关的调试信息增强追踪结果。
