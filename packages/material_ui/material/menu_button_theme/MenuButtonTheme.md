---
title: MenuButtonTheme
slug: MenuButtonTheme-class
---

Overrides the default [ButtonStyle] of its [MenuItemButton] and [SubmenuButton] descendants.

See also:

- [MenuButtonThemeData], which is used to configure this theme.
- [MenuTheme], the theme used to configure the look of the menus themselves.
- [MenuItemButton.defaultStyleOf] and [SubmenuButton.defaultStyleOf] which return the default [ButtonStyle]s for menu buttons.
- [MenuItemButton.styleFrom] and [SubmenuButton.styleFrom], which converts simple values into a [ButtonStyle] that's consistent with their respective defaults.
- [ThemeData.menuButtonTheme], which can be used to override the default [ButtonStyle] for [MenuItemButton]s and [SubmenuButton]s below the overall [Theme].

## 构造函数

### new

```dart
const MenuButtonTheme({
  Key? key,
  required MenuButtonThemeData data,
  required Widget child,
})
```

Create a [MenuButtonTheme].

## 静态方法

### of

```dart
MenuButtonThemeData of(BuildContext context)
```

The closest instance of this class that encloses the given context.

If there is no enclosing [MenuButtonTheme] widget, then [ThemeData.menuButtonTheme] is used.

Typical usage is as follows:

```dart
MenuButtonThemeData theme = MenuButtonTheme.of(context);
```

## 实例属性

### data

The configuration of this theme.
