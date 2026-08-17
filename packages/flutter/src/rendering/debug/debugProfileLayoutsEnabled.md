---
title: debugProfileLayoutsEnabled
slug: debugProfileLayoutsEnabled-variable
---

为每次 [RenderObject] 布局添加 [Timeline] 事件。

此标志所暴露的时间信息并不能代表实际的布局开销，因为添加时间线事件本身的开销相对于每个对象的布局耗时而言是相当可观的。不过，它可以在时间线中揭示出意料之外的布局行为。

在调试构建（debug build）中，追踪信息里会包含额外的信息（例如正在被布局的渲染对象的属性）。收集这些数据的开销较大，还会进一步使这些追踪结果无法代表实际性能。在性能分析构建（profile build）中会省略这些数据。

关于 Flutter 性能调试的更多信息，请参阅 <https://docs.flutter.dev/perf/ui-performance>。

另请参阅：

- [debugPrintLayouts]，为布局执行类似操作，但使用控制台输出。
- [debugProfileBuildsEnabled]，为正在重建的组件执行类似操作。
- [debugProfilePaintsEnabled]，为绘制执行类似操作。
- [debugEnhanceLayoutTimelineArguments]，用与 [RenderObject] 布局相关的调试信息增强追踪结果。
