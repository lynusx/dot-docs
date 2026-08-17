---
title: debugPrintLayouts
slug: debugPrintLayouts-variable
---

记录每帧被布局的脏渲染对象。

与 [debugPrintBeginFrameBanner] 结合使用，可以将渲染树初始挂载（例如在 [runApp] 调用中）所触发的布局，与管线正常触发的布局区分开来。

与 [debugPrintMarkNeedsLayoutStacks] 结合使用，可以观察渲染对象的脏／净生命周期变化。

另请参阅：

- [debugProfileLayoutsEnabled]，为布局执行类似操作，但使用时间线视图呈现。
- [debugProfilePaintsEnabled]，为绘制执行类似操作，但使用时间线视图呈现。
- [debugPrintRebuildDirtyWidgets]，为正在重建的组件执行类似操作。
- [RendererBinding.drawFrame] 处的相关讨论。
