---
title: showLicensePage
slug: showLicensePage-function
---

```dart
void showLicensePage({
  required BuildContext context,
  String? applicationName,
  String? applicationVersion,
  Widget? applicationIcon,
  String? applicationLegalese,
  bool useRootNavigator = false,
})
```

显示一个 [LicensePage]，其中展示应用程序所用软件的许可证。

应用程序相关参数与 [LicensePage] 上的属性一一对应。

`context` 参数用于查找该页面所使用的 [Navigator]。

`useRootNavigator` 参数用于确定将该页面推送到距给定 `context` 最远还是最近的 [Navigator]。默认值为 `false`。

如果应用程序有 [Drawer]，请考虑使用 [AboutListTile] 而不是直接调用此函数。

由 [showAboutDialog] 显示的 [AboutDialog] 包含一个按钮，调用 [showLicensePage]。

[LicensePage] 上显示的许可证来自 [LicenseRegistry] API 的返回值，可以用它向列表中添加更多许可证。
