---
title: PopupMenuThemeData
slug: PopupMenuThemeData-class
---

Defines the visual properties of the routes used to display popup menus as well as [PopupMenuItem] and [PopupMenuDivider] widgets.

Descendant widgets obtain the current [PopupMenuThemeData] object using [PopupMenuTheme.of]. Instances of [PopupMenuThemeData] can be customized with [PopupMenuThemeData.copyWith].

Typically, a [PopupMenuThemeData] is specified as part of the overall [Theme] with [ThemeData.popupMenuTheme]. Otherwise, [PopupMenuTheme] can be used to configure its own widget subtree.

All [PopupMenuThemeData] properties are `null` by default. If any of these properties are null, the popup menu will provide its own defaults.

See also:

- [ThemeData], which describes the overall theme information for the application.

## 构造函数

### new

```dart
const PopupMenuThemeData({
  Color? color,
  ShapeBorder? shape,
  EdgeInsetsGeometry? menuPadding,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  TextStyle? textStyle,
  WidgetStateProperty<TextStyle?>? labelTextStyle,
  bool? enableFeedback,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  PopupMenuPosition? position,
  Color? iconColor,
  double? iconSize,
})
```

Creates the set of properties used to configure [PopupMenuTheme].

## 静态方法

### lerp

```dart
PopupMenuThemeData? lerp(
  PopupMenuThemeData? a,
  PopupMenuThemeData? b,
  double t,
)
```

Linearly interpolate between two popup menu themes.

If both arguments are null, then null is returned.

{@macro dart.ui.shadow.lerp}

## 实例属性

### color

The background color of the popup menu.

### elevation

The elevation of the popup menu.

### enableFeedback

If specified, defines the feedback property for [PopupMenuButton].

If [PopupMenuButton.enableFeedback] is provided, [enableFeedback] is ignored.

### iconColor

The color of the icon in the popup menu button.

### iconSize

The size of the icon in the popup menu button.

### labelTextStyle

You can use this to specify a different style of the label when the popup menu item is enabled and disabled.

### menuPadding

If specified, the padding of the popup menu.

If [PopupMenuButton.menuPadding] is provided, [menuPadding] is ignored.

### mouseCursor

{@macro flutter.material.popupmenu.mouseCursor}

If specified, overrides the default value of [PopupMenuItem.mouseCursor].

### position

Whether the popup menu is positioned over or under the popup menu button.

When not set, the position defaults to [PopupMenuPosition.over] which makes the popup menu appear directly over the button that was used to create it.

### shadowColor

The color used to paint shadow below the popup menu.

### shape

The shape of the popup menu.

### surfaceTintColor

The color used as an overlay on [color] of the popup menu.

### textStyle

The text style of items in the popup menu.

## 实例方法

### copyWith

```dart
PopupMenuThemeData copyWith({
  Color? color,
  ShapeBorder? shape,
  EdgeInsetsGeometry? menuPadding,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  TextStyle? textStyle,
  WidgetStateProperty<TextStyle?>? labelTextStyle,
  bool? enableFeedback,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  PopupMenuPosition? position,
  Color? iconColor,
  double? iconSize,
})
```

Creates a copy of this object with the given fields replaced with the new values.
