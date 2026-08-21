---
title: LicensePage
slug: LicensePage-class
---

一个显示应用程序所用软件许可证的页面。

要显示 [LicensePage]，请使用 [showLicensePage]。

由 [showAboutDialog] 和 [AboutListTile] 显示的 [AboutDialog] 包含一个按钮，调用 [showLicensePage]。

[LicensePage] 上显示的许可证来自 [LicenseRegistry] API 的返回值，可以用它向列表中添加更多许可证。

## 构造函数

### new

```dart
const LicensePage({
  super.key,
  String? applicationName,
  String? applicationVersion,
  Widget? applicationIcon,
  String? applicationLegalese,
})
```

创建一个显示应用程序所用软件许可证的页面。

所有参数都是可选的。如果省略应用程序名称，将从最近的 [Title] 组件推导得出。版本号和法律声明值默认为空字符串。

[LicensePage] 上显示的许可证来自 [LicenseRegistry] API 的返回值，可以用它向列表中添加更多许可证。

## 实例属性

### applicationIcon

在应用程序名称下方显示的图标。

默认不显示图标。

通常这会是一个 [ImageIcon] 组件。它应遵循 [IconTheme] 的 [IconThemeData.size]。

### applicationLegalese

以小号字体显示的字符串。

通常是版权声明。

默认为空字符串。

### applicationName

应用程序的名称。

默认为 [Title.title] 的值（如果能找到 [Title] 组件）。否则默认为 [Platform.resolvedExecutable]。

### applicationVersion

此应用程序构建版本的版本号。

该字符串显示在应用程序名称下方。

默认为空字符串。
