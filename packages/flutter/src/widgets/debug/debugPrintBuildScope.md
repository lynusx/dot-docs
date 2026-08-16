---
title: debugPrintBuildScope
slug: debugPrintBuildScope-variable
---

记录所有对 [BuildOwner.buildScope] 的调用。

与 [debugPrintScheduleBuildForStacks] 结合使用，可以追踪某次 [State.setState] 调用何时得到处理。

与 [debugPrintRebuildDirtyWidgets] 或 [debugPrintBeginFrameBanner] 结合使用，可以区分由组件树初始挂载（例如在 [runApp] 调用中）触发的构建，与由渲染管线常规触发的构建。

另请参阅：

- [WidgetsBinding.drawFrame]，它驱动构建与渲染管线以生成一帧画面。
