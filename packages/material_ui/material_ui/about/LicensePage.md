---
title: LicensePage
slug: LicensePage-class
---

A page that shows licenses for software used by the application.

To show a [LicensePage], use [showLicensePage].

The [AboutDialog] shown by [showAboutDialog] and [AboutListTile] includes a button that calls [showLicensePage].

The licenses shown on the [LicensePage] are those returned by the [LicenseRegistry] API, which can be used to add more licenses to the list.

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

Creates a page that shows licenses for software used by the application.

The arguments are all optional. The application name, if omitted, will be derived from the nearest [Title] widget. The version and legalese values default to the empty string.

The licenses shown on the [LicensePage] are those returned by the [LicenseRegistry] API, which can be used to add more licenses to the list.

## 实例属性

### applicationIcon

The icon to show below the application name.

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
