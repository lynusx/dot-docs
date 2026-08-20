---
title: MenuThemeData
slug: MenuThemeData-class
---

Defines the configuration of the submenus created by the [SubmenuButton], [MenuBar], or [MenuAnchor] widgets.

Descendant widgets obtain the current [MenuThemeData] object using [MenuTheme.of].

Typically, a [MenuThemeData] is specified as part of the overall [Theme] with [ThemeData.menuTheme]. Otherwise, [MenuTheme] can be used to configure its own widget subtree.

All [MenuThemeData] properties are `null` by default. If any of these properties are null, the menu bar will provide its own defaults.

See also:

- [ThemeData], which describes the overall theme for the application.
- [MenuBarThemeData], which describes the theme for the menu bar itself in a [MenuBar] widget.

## 构造函数

### new

```dart
const MenuThemeData({
  MenuStyle? style,
  WidgetStateProperty<Widget?>? submenuIcon,
})
```

Creates a const set of properties used to configure [MenuTheme].

## 静态方法

### lerp

```dart
MenuThemeData? lerp(MenuThemeData? a, MenuThemeData? b, double t)
```

Linearly interpolate between two menu button themes.

## 实例属性

### style

The [MenuStyle] of a [SubmenuButton] menu.

Any values not set in the [MenuStyle] will use the menu default for that property.

### submenuIcon

If provided, the widget replaces the default [SubmenuButton] arrow icon.

Resolves in the following states:

- [WidgetState.disabled].
- [WidgetState.hovered].
- [WidgetState.focused].
