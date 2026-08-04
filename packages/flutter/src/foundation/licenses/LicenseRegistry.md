---
title: LicenseRegistry
slug: LicenseRegistry-class
---

A registry for packages to add licenses to, so that they can be displayed together in an interface such as the [LicensePage].

Packages can register their licenses using [addLicense]. User interfaces that wish to show all the licenses can obtain them by calling [licenses].

The flutter tool will automatically collect the contents of all the LICENSE files found at the root of each package into a single NOTICES file (or its compressed variant, `NOTICES.Z`) in the default asset bundle. Each license in that file is separated from the next by a line of eighty hyphens (`-`), and begins with a list of package names that the license applies to, one to a line, separated from the license text by a blank line. The `services` package registers a license collector that splits that file and adds each entry to the registry.

The LICENSE files in each package can either consist of a single license, or can be in the format described above. In the latter case, each component license and list of package names is merged independently.

See also:

- [showAboutDialog], which shows a Material-style dialog with information about the application, including a button that shows a [LicensePage] that uses this API to select licenses to show.
- [AboutListTile], which is a widget that can be added to a [Drawer]. When tapped it calls [showAboutDialog].

## 静态属性

### licenses
no setter
Returns the licenses that have been registered.

Generating the list of licenses is expensive.

## 静态方法

### addLicense

```dart
void addLicense(LicenseEntryCollector collector)
```

Adds licenses to the registry.

To avoid actually manipulating the licenses unless strictly necessary, licenses are added by adding a closure that returns a list of [LicenseEntry] objects. The closure is only called if [licenses] is itself called; in normal operation, if the user does not request to see the licenses, the closure will not be called.

### reset

```dart
void reset()
```

Resets the internal state of [LicenseRegistry].

Intended for use in testing.

