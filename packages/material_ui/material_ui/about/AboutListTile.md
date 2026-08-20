---
title: AboutListTile
slug: AboutListTile-class
---

A [ListTile] that shows an about box.

This widget is often added to an app's [Drawer]. When tapped it shows an about box dialog with [showAboutDialog].

The about box will include a button that shows licenses for software used by the application. The licenses shown are those returned by the [LicenseRegistry] API, which can be used to add more licenses to the list.

If your application does not have a [Drawer], you should provide an affordance to call [showAboutDialog] or (at least) [showLicensePage].

<callout-box>

This sample shows two ways to open [AboutDialog]. The first one uses an [AboutListTile], and the second uses the [showAboutDialog] function.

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

Creates a list tile for showing an about box.

The arguments are all optional. The application name, if omitted, will be derived from the nearest [Title] widget. The version, icon, and legalese values default to the empty string.

## 实例属性

### aboutBoxChildren

Widgets to add to the [AboutDialog] after the name, version, and legalese.

This could include a link to a Web site, some descriptive text, credits, or other information to show in the about box.

Defaults to nothing.

### applicationIcon

The icon to show next to the application name in the [AboutDialog].

By default no icon is shown.

Typically this will be an [ImageIcon] widget. It should honor the [IconTheme]'s [IconThemeData.size].

This is not necessarily the same as the icon shown on the drawer item itself, which is controlled by the [icon] property.

### applicationLegalese

A string to show in small print in the [AboutDialog].

Typically this is a copyright notice.

Defaults to the empty string.

### applicationName

The name of the application.

This string is used in the default label for this drawer item (see [child]) and as the caption of the [AboutDialog] that is shown.

Defaults to the value of [Title.title], if a [Title] widget can be found. Otherwise, defaults to [Platform.resolvedExecutable].

### applicationVersion

The version of this build of the application.

This string is shown under the application name in the [AboutDialog].

Defaults to the empty string.

### child

The label to show on this drawer item.

Defaults to a text widget that says "About Foo" where "Foo" is the application name specified by [applicationName].

### dense

Whether this list tile is part of a vertically dense list.

If this property is null, then its value is based on [ListTileThemeData.dense].

Dense list tiles default to a smaller height.

### icon

The icon to show for this drawer item.

By default no icon is shown.

This is not necessarily the same as the image shown in the dialog box itself; which is controlled by the [applicationIcon] property.
