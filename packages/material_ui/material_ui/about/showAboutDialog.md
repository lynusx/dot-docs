---
title: showAboutDialog
slug: showAboutDialog-function
---

```dart
void showAboutDialog({
  required BuildContext context,
  String? applicationName,
  String? applicationVersion,
  Widget? applicationIcon,
  String? applicationLegalese,
  List<Widget>? children,
  bool barrierDismissible = true,
  Color? barrierColor,
  String? barrierLabel,
  bool useRootNavigator = true,
  RouteSettings? routeSettings,
  Offset? anchorPoint,
})
```

显示一个 [AboutDialog]，描述该应用程序，并提供一个按钮用于显示应用程序所用软件的许可证。

这些参数与 [AboutDialog] 上的属性一一对应。

如果应用程序有 [Drawer]，请考虑使用 [AboutListTile] 而不是直接调用此函数。

如果你的应用程序不需要关于框，你至少应该提供一个入口来调用 [showLicensePage]。

[LicensePage] 上显示的许可证来自 [LicenseRegistry] API 的返回值，可以用它向列表中添加更多许可证。

[context]、[barrierDismissible]、[barrierColor]、[barrierLabel]、[useRootNavigator]、[routeSettings] 和 [anchorPoint] 参数会被传递给 [showDialog]，其文档中讨论了这些参数的用法。
