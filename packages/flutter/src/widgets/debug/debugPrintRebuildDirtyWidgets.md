---
title: debugPrintRebuildDirtyWidgets
slug: debugPrintRebuildDirtyWidgets-variable
---

记录每帧被构建的脏组件。

与 [debugPrintBuildScope] 或 [debugPrintBeginFrameBanner] 结合使用，可以区分由组件树初始挂载（例如在 [runApp] 调用中）触发的构建，与由渲染管线常规触发的构建。

与 [debugPrintScheduleBuildForStacks] 结合使用，可以观察某个组件的脏/干净生命周期。

若想获得类似信息，但通过 Flutter DevTools 提供的时间线展示，而不是在控制台中查看（那里信息量可能过大），可以考虑使用 [debugProfileBuildsEnabled]。

另请参阅：

- [WidgetsBinding.drawFrame]，它驱动构建与渲染管线以生成一帧画面。
