---
title: BottomNavigationBarThemeData
slug: BottomNavigationBarThemeData-class
---

Defines default property values for descendant [BottomNavigationBar] widgets.

Descendant widgets obtain the current [BottomNavigationBarThemeData] object using [BottomNavigationBarTheme.of]. Instances of [BottomNavigationBarThemeData] can be customized with [BottomNavigationBarThemeData.copyWith].

Typically a [BottomNavigationBarThemeData] is specified as part of the overall [Theme] with [ThemeData.bottomNavigationBarTheme].

All [BottomNavigationBarThemeData] properties are `null` by default. When null, the [BottomNavigationBar]'s build method provides defaults.

See also:

- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const BottomNavigationBarThemeData({
  Color? backgroundColor,
  double? elevation,
  IconThemeData? selectedIconTheme,
  IconThemeData? unselectedIconTheme,
  Color? selectedItemColor,
  Color? unselectedItemColor,
  TextStyle? selectedLabelStyle,
  TextStyle? unselectedLabelStyle,
  bool? showSelectedLabels,
  bool? showUnselectedLabels,
  BottomNavigationBarType? type,
  bool? enableFeedback,
  BottomNavigationBarLandscapeLayout? landscapeLayout,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
})
```

Creates a theme that can be used for [ThemeData.bottomNavigationBarTheme].

## 静态方法

### lerp

```dart
BottomNavigationBarThemeData lerp(
  BottomNavigationBarThemeData? a,
  BottomNavigationBarThemeData? b,
  double t,
)
```

Linearly interpolate between two [BottomNavigationBarThemeData].

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

The color of the [BottomNavigationBar] itself.

See [BottomNavigationBar.backgroundColor].

### elevation

The z-coordinate of the [BottomNavigationBar].

See [BottomNavigationBar.elevation].

### enableFeedback

If specified, defines the feedback property for [BottomNavigationBar].

If [BottomNavigationBar.enableFeedback] is provided, [enableFeedback] is ignored.

### landscapeLayout

If non-null, overrides the [BottomNavigationBar.landscapeLayout] property.

### mouseCursor

If specified, overrides the default value of [BottomNavigationBar.mouseCursor].

### selectedIconTheme

The size, opacity, and color of the icon in the currently selected [BottomNavigationBarItem.icon].

If [BottomNavigationBar.selectedIconTheme] is non-null on the widget, the whole [IconThemeData] from the widget will be used over this [selectedIconTheme].

See [BottomNavigationBar.selectedIconTheme].

### selectedItemColor

The color of the selected [BottomNavigationBarItem.icon] and [BottomNavigationBarItem.label].

See [BottomNavigationBar.selectedItemColor].

### selectedLabelStyle

The [TextStyle] of the [BottomNavigationBarItem] labels when they are selected.

See [BottomNavigationBar.selectedLabelStyle].

### showSelectedLabels

Whether the labels are shown for the selected [BottomNavigationBarItem].

See [BottomNavigationBar.showSelectedLabels].

### showUnselectedLabels

Whether the labels are shown for the unselected [BottomNavigationBarItem]s.

See [BottomNavigationBar.showUnselectedLabels].

### type

Defines the layout and behavior of a [BottomNavigationBar].

See [BottomNavigationBar.type].

### unselectedIconTheme

The size, opacity, and color of the icon in the currently unselected [BottomNavigationBarItem.icon]s.

If [BottomNavigationBar.unselectedIconTheme] is non-null on the widget, the whole [IconThemeData] from the widget will be used over this [unselectedIconTheme].

See [BottomNavigationBar.unselectedIconTheme].

### unselectedItemColor

The color of the unselected [BottomNavigationBarItem.icon] and [BottomNavigationBarItem.label]s.

See [BottomNavigationBar.unselectedItemColor].

### unselectedLabelStyle

The [TextStyle] of the [BottomNavigationBarItem] labels when they are not selected.

See [BottomNavigationBar.unselectedLabelStyle].

## 实例方法

### copyWith

```dart
BottomNavigationBarThemeData copyWith({
  Color? backgroundColor,
  double? elevation,
  IconThemeData? selectedIconTheme,
  IconThemeData? unselectedIconTheme,
  Color? selectedItemColor,
  Color? unselectedItemColor,
  TextStyle? selectedLabelStyle,
  TextStyle? unselectedLabelStyle,
  bool? showSelectedLabels,
  bool? showUnselectedLabels,
  BottomNavigationBarType? type,
  bool? enableFeedback,
  BottomNavigationBarLandscapeLayout? landscapeLayout,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
})
```

Creates a copy of this object but with the given fields replaced with the new values.
