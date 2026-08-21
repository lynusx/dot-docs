---
title: ScaffoldFeatureController
slug: ScaffoldFeatureController-class
---

用于控制 [Scaffold] 某个特性（feature）的接口。

通常从 [ScaffoldMessengerState.showSnackBar] 或 [ScaffoldState.showBottomSheet] 获取。

## 实例属性

### close

从 Scaffold 中移除该特性（例如底部工作表、snack bar 或 Material 横幅）。

### closed

无设置器
当此对象所控制的特性不再可见时完成。

### setState

将该特性（例如底部工作表或 snack bar）标记为需要重建。
