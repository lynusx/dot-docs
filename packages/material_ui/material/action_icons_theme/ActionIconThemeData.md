---
title: ActionIconThemeData
slug: ActionIconThemeData-class
---

A [ActionIconThemeData] that overrides the default icons of [BackButton], [CloseButton], [DrawerButton], and [EndDrawerButton] with [ActionIconTheme.of] or the overall [Theme]'s [ThemeData.actionIconTheme].

## 构造函数

### new

```dart
const ActionIconThemeData({
  WidgetBuilder? backButtonIconBuilder,
  WidgetBuilder? closeButtonIconBuilder,
  WidgetBuilder? drawerButtonIconBuilder,
  WidgetBuilder? endDrawerButtonIconBuilder,
})
```

Creates an [ActionIconThemeData].

The builders [backButtonIconBuilder], [closeButtonIconBuilder], [drawerButtonIconBuilder], [endDrawerButtonIconBuilder] may be null.

## 静态方法

### lerp

```dart
ActionIconThemeData? lerp(
  ActionIconThemeData? a,
  ActionIconThemeData? b,
  double t,
)
```

Linearly interpolate between two action icon themes.

## 实例属性

### backButtonIconBuilder

Overrides [BackButtonIcon]'s icon.

If [backButtonIconBuilder] is null, then [BackButtonIcon] fallbacks to the platform's default back button icon.

### closeButtonIconBuilder

Overrides [CloseButtonIcon]'s icon.

If [closeButtonIconBuilder] is null, then [CloseButtonIcon] fallbacks to the platform's default close button icon.

### drawerButtonIconBuilder

Overrides [DrawerButtonIcon]'s icon.

If [drawerButtonIconBuilder] is null, then [DrawerButtonIcon] fallbacks to the platform's default drawer button icon.

### endDrawerButtonIconBuilder

Overrides [EndDrawerButtonIcon]'s icon.

If [endDrawerButtonIconBuilder] is null, then [EndDrawerButtonIcon] fallbacks to the platform's default end drawer button icon.

## 实例方法

### copyWith

```dart
ActionIconThemeData copyWith({
  WidgetBuilder? backButtonIconBuilder,
  WidgetBuilder? closeButtonIconBuilder,
  WidgetBuilder? drawerButtonIconBuilder,
  WidgetBuilder? endDrawerButtonIconBuilder,
})
```

Creates a copy of this object but with the given fields replaced with the new values.
