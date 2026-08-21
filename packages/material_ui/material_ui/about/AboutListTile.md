---
title: AboutListTile
slug: AboutListTile-class
---

一个显示关于框的 [ListTile]。

此组件通常被添加到应用程序的 [Drawer] 中。点击时，它会通过 [showAboutDialog] 显示一个关于对话框。

该关于框会包含一个按钮，用于显示应用程序所用软件的许可证。显示的许可证来自 [LicenseRegistry] API 的返回值，可以用它向列表中添加更多许可证。

如果你的应用程序没有 [Drawer]，你应该提供一个入口来调用 [showAboutDialog]，或者至少调用 [showLicensePage]。

<callout-box>

此示例展示了两种打开 [AboutDialog] 的方式。第一种使用 [AboutListTile]，第二种使用 [showAboutDialog] 函数。

{@macro material_ui.dartpad_guide}

{@example /example/lib/about/about_list_tile.0.dart#body}

</callout-box>

## 构造函数

### new

```dart
const AboutListTile({
  super.key,
  Widget? icon,
  Widget? child,
  String? applicationName,
  String? applicationVersion,
  Widget? applicationIcon,
  String? applicationLegalese,
  List<Widget>? aboutBoxChildren,
  bool? dense,
})
```

创建一个用于显示关于框的列表项。

所有参数都是可选的。如果省略应用程序名称，将从最近的 [Title] 组件推导得出。版本号、图标和法律声明值默认为空字符串。

## 实例属性

### aboutBoxChildren

在名称、版本号和法律声明之后添加到 [AboutDialog] 中的组件。

其中可以包括指向网站的链接、一些描述性文字、致谢名单，或其他要在关于框中显示的信息。

默认不显示任何内容。

### applicationIcon

在 [AboutDialog] 中应用程序名称旁边显示的图标。

默认不显示图标。

通常这会是一个 [ImageIcon] 组件。它应遵循 [IconTheme] 的 [IconThemeData.size]。

这不一定与抽屉项本身显示的图标相同，后者由 [icon] 属性控制。

### applicationLegalese

在 [AboutDialog] 中以小号字体显示的字符串。

通常是版权声明。

默认为空字符串。

### applicationName

应用程序的名称。

该字符串用作此抽屉项的默认标签文字（参见 [child]），也用作所显示的 [AboutDialog] 的标题。

默认为 [Title.title] 的值（如果能找到 [Title] 组件）。否则默认为 [Platform.resolvedExecutable]。

### applicationVersion

此应用程序构建版本的版本号。

该字符串显示在 [AboutDialog] 中应用程序名称下方。

默认为空字符串。

### child

在此抽屉项上显示的标签。

默认为一个文本组件，内容为"About Foo"，其中"Foo"是由 [applicationName] 指定的应用程序名称。

### dense

此列表项是否属于纵向紧凑列表的一部分。

如果此属性为 null，则其值基于 [ListTileThemeData.dense]。

紧凑列表项默认高度更小。

### icon

在此抽屉项上显示的图标。

默认不显示图标。

这不一定与对话框本身显示的图片相同，后者由 [applicationIcon] 属性控制。
