---
title: MenuBarTheme
slug: MenuBarTheme-class
---

An inherited widget that defines the configuration for the [MenuBar] widgets in this widget's descendants.

This class defines the visual properties of [MenuBar] widgets themselves, but not their submenus. Those properties are defined by [MenuTheme] or [MenuButtonTheme] instead.

Values specified here are used for [MenuBar]'s properties that are not given an explicit non-null value.

See also:

- [MenuStyle], a configuration object that holds attributes of a menu, and is used by this theme to define those attributes.
- [MenuTheme], which does the same thing for the menus created by a [SubmenuButton] or [MenuAnchor].
- [MenuButtonTheme], which does the same thing for the [MenuItemButton]s inside of the menus.
- [SubmenuButton], a button that manages a submenu that uses these properties.
- [MenuBar], a widget that creates a menu bar that can use [SubmenuButton]s.

## 构造函数

### new

```dart
const MenuBarTheme({
  super.key,
  required MenuBarThemeData data,
  required super.child,
})
```

Creates a theme that controls the configurations for [MenuBar] and [MenuItemButton] in its widget subtree.

## 静态方法

### of

```dart
MenuBarThemeData of(BuildContext context)
```

Returns the closest instance of this class's [data] value that encloses the given context. If there is no ancestor, it returns [ThemeData.menuBarTheme].

Typical usage is as follows:

```dart
MenuBarThemeData theme = MenuBarTheme.of(context);
```

## 实例属性

### data

The properties to set for [MenuBar] in this widget's descendants.
