---
title: SnackBarBehavior
slug: SnackBarBehavior-enum
---

定义 [SnackBar] 应出现在 [Scaffold] 中的位置，以及当脚手架同时包含 [FloatingActionButton] 或 [BottomNavigationBar] 时，该位置应如何调整。

## 枚举值

### fixed

将 [SnackBar] 固定在 [Scaffold] 的底部。

例外情况是，[SnackBar] 会显示在 [BottomNavigationBar] 或 [NavigationBar] 之上。此外，[SnackBar] 还会将 [Scaffold] 内其他非固定组件向上推（例如 [FloatingActionButton]）。

### floating

此行为会使 [SnackBar] 显示在 [Scaffold] 中其他组件之上，包括显示在 [BottomNavigationBar] 或 [NavigationBar] 之上，以及在浮动操作按钮位于底部时显示在 [FloatingActionButton] 之上。当浮动操作按钮的位置在顶部时，此行为会使 [SnackBar] 显示在 [Scaffold] 中除浮动操作按钮之外的其他组件之上。

更多细节请参阅 <https://material.io/design/components/snackbars.html>。
