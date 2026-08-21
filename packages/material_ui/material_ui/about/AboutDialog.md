---
title: AboutDialog
slug: AboutDialog-class
---

一个关于框（about box）。这是一个对话框，显示应用程序的图标、名称、版本号和版权信息，并附带一个按钮，用于显示应用程序所用软件的许可证。

要显示 [AboutDialog]，请使用 [showAboutDialog]。

关于 [AboutDialog] 的更多内容，请参阅 [Flutter YouTube 频道](https://www.youtube.com/watch?v=YFCSODyFxbE)。

如果应用程序有 [Drawer]，[AboutListTile] 组件可以让显示关于对话框的过程更简单。

由 [showAboutDialog] 显示的 [AboutDialog] 包含一个按钮，调用 [showLicensePage]。

[LicensePage] 上显示的许可证来自 [LicenseRegistry] API 的返回值，可以用它向列表中添加更多许可证。

## 构造函数

### new

```dart
const AboutDialog({
  super.key,
  String? applicationName,
  String? applicationVersion,
  Widget? applicationIcon,
  String? applicationLegalese,
  List<Widget>? children,
})
```

创建一个关于框。

所有参数都是可选的。如果省略应用程序名称，将从最近的 [Title] 组件推导得出。版本号、图标和法律声明值默认为空字符串。

### adaptive

```dart
const AboutDialog.adaptive({
  Key? key,
  String? applicationName,
  String? applicationVersion,
  Widget? applicationIcon,
  String? applicationLegalese,
  List<Widget>? children,
})
```

根据目标平台是 iOS 还是 macOS，遵循 Material 设计的[跨平台指南](https://material.io/design/platform-guidance/cross-platform-adaptation.html)，创建一个自适应的 [AboutDialog]。

通常作为 [showAdaptiveAboutDialog] 的子组件传入，该函数会根据平台以不同方式显示 [AboutDialog]。

此构造函数提供与默认 [AboutDialog] 构造函数相同的自定义选项，允许你指定应用程序的 [applicationName]、[applicationVersion]、[applicationIcon]、[applicationLegalese]，以及对话框中显示的其他 [children]。

目标平台基于当前的 [Theme]：[ThemeData.platform]。

## 实例属性

### applicationIcon

在应用程序名称旁边显示的图标。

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

### children

在名称、版本号和法律声明之后添加到对话框中的组件。

其中可以包括指向网站的链接、一些描述性文字、致谢名单，或其他要在关于框中显示的信息。

默认不显示任何内容。
