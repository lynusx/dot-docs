---
title: AboutDialog
slug: AboutDialog-class
---

An about box. This is a dialog box with the application's icon, name, version number, and copyright, plus a button to show licenses for software used by the application.

To show an [AboutDialog], use [showAboutDialog].

Learn more about [AboutDialog] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=YFCSODyFxbE).

If the application has a [Drawer], the [AboutListTile] widget can make the process of showing an about dialog simpler.

The [AboutDialog] shown by [showAboutDialog] includes a button that calls [showLicensePage].

The licenses shown on the [LicensePage] are those returned by the [LicenseRegistry] API, which can be used to add more licenses to the list.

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

Creates an about box.

The arguments are all optional. The application name, if omitted, will be derived from the nearest [Title] widget. The version, icon, and legalese values default to the empty string.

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

Creates an adaptive [AboutDialog] based on whether the target platform is iOS or macOS, following Material design's [Cross-platform guidelines](https://material.io/design/platform-guidance/cross-platform-adaptation.html).

Typically passed as a child of [showAdaptiveAboutDialog], which will display the [AboutDialog] differently based on platform.

This constructor offers the same customization options as the default [AboutDialog] constructor, allowing you to specify the application's [applicationName], [applicationVersion], [applicationIcon], [applicationLegalese], and additional [children] that appear in the dialog.

The target platform is based on the current [Theme]: [ThemeData.platform].

## 实例属性

### applicationIcon

The icon to show next to the application name.

By default no icon is shown.

Typically this will be an [ImageIcon] widget. It should honor the [IconTheme]'s [IconThemeData.size].

### applicationLegalese

A string to show in small print.

Typically this is a copyright notice.

Defaults to the empty string.

### applicationName

The name of the application.

Defaults to the value of [Title.title], if a [Title] widget can be found. Otherwise, defaults to [Platform.resolvedExecutable].

### applicationVersion

The version of this build of the application.

This string is shown under the application name.

Defaults to the empty string.

### children

Widgets to add to the dialog box after the name, version, and legalese.

This could include a link to a Web site, some descriptive text, credits, or other information to show in the about box.

Defaults to nothing.
