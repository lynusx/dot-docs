---
title: NavigationDestination
slug: NavigationDestination-class
---

A Material 3 [NavigationBar] destination.

Displays a label below an icon. Use with [NavigationBar.destinations].

See also:

- [NavigationBar], for an interactive code sample.

## 构造函数

### new

```dart
const NavigationDestination({
  super.key,
  required Widget icon,
  Widget? selectedIcon,
  required String label,
  String? tooltip,
  bool enabled = true,
})
```

Creates a navigation bar destination with an icon and a label, to be used in the [NavigationBar.destinations].

## 实例属性

### enabled

Indicates that this destination is selectable.

Defaults to true.

### icon

The [Widget] (usually an [Icon]) that's displayed for this [NavigationDestination].

The icon will use [NavigationBarThemeData.iconTheme]. If this is null, the default [IconThemeData] would use a size of 24.0 and [ColorScheme.onSurface].

### label

The text label that appears below the icon of this [NavigationDestination].

The accompanying [Text] widget will use [NavigationBarThemeData.labelTextStyle]. If this is null, the default text style will use [TextTheme.labelMedium] with [ColorScheme.onSurface] when the destination is selected and [ColorScheme.onSurfaceVariant] when the destination is unselected. If [ThemeData.useMaterial3] is false, then the default text style will use [TextTheme.labelSmall] with [ColorScheme.onSurface].

### selectedIcon

The optional [Widget] (usually an [Icon]) that's displayed when this [NavigationDestination] is selected.

If [selectedIcon] is non-null, the destination will fade from [icon] to [selectedIcon] when this destination goes from unselected to selected.

The icon will use [NavigationBarThemeData.iconTheme] with [WidgetState.selected]. If this is null, the default [IconThemeData] would use a size of 24.0 and [ColorScheme.onSurface].

### tooltip

The text to display in the tooltip for this [NavigationDestination], when the user long presses the destination.

If [tooltip] is an empty string, no tooltip will be used.

Defaults to null, in which case the [label] text will be used.
