---
title: debugPrintScheduleBuildForStacks
slug: debugPrintScheduleBuildForStacks-variable
---

记录把组件标记为需要重建的调用栈。

每当 [BuildOwner.scheduleBuildFor] 把某个元素加入脏列表时都会触发这一记录。这通常是调用了 [Element.markNeedsBuild] 的结果，而后者本身通常又是调用 [State.setState] 的结果。

要查看组件何时被重建，参见 [debugPrintRebuildDirtyWidgets]。

要查看脏列表何时被清空，参见 [debugPrintBuildScope]。

要查看帧何时被调度，参见 [debugPrintScheduleFrameStacks]。
