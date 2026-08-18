---
title: DrawerThemeData
slug: DrawerThemeData-class
---

Defines default property values for descendant [Drawer] widgets.

Descendant widgets obtain the current [DrawerThemeData] object using [DrawerTheme.of]. Instances of [DrawerThemeData] can be customized with [DrawerThemeData.copyWith].

Typically a [DrawerThemeData] is specified as part of the overall [Theme] with [ThemeData.drawerTheme].

All [DrawerThemeData] properties are `null` by default.

See also:

- [DrawerTheme], an [InheritedWidget] that propagates the theme down its subtree.
- [ThemeData], which describes the overall theme information for the application and can customize a drawer using [ThemeData.drawerTheme].

## 构造函数

### new

```dart
const DrawerThemeData({
  Color? backgroundColor,
  Color? scrimColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  ShapeBorder? shape,
  ShapeBorder? endShape,
  double? width,
  Clip? clipBehavior,
})
```

Creates a theme that can be used for [ThemeData.drawerTheme] and [DrawerTheme].

## 静态方法

### lerp

```dart
DrawerThemeData? lerp(
  DrawerThemeData? a,
  DrawerThemeData? b,
  double t,
)
```

Linearly interpolate between two drawer themes.

If both arguments are null then null is returned.

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

Overrides the default value of [Drawer.backgroundColor].

### clipBehavior

Overrides the default value of [Drawer.clipBehavior].

### elevation

Overrides the default value of [Drawer.elevation].

### endShape

Overrides the default value of [Drawer.shape] for an end drawer.

### scrimColor

Overrides the default value of [DrawerController.scrimColor].

### shadowColor

Overrides the default value for [Drawer.shadowColor].

### shape

Overrides the default value of [Drawer.shape].

### surfaceTintColor

Overrides the default value for [Drawer.surfaceTintColor].

### width

Overrides the default value of [Drawer.width].

## 实例方法

### copyWith

```dart
DrawerThemeData copyWith({
  Color? backgroundColor,
  Color? scrimColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  ShapeBorder? shape,
  ShapeBorder? endShape,
  double? width,
  Clip? clipBehavior,
})
```

Creates a copy of this object with the given fields replaced with the new values.
