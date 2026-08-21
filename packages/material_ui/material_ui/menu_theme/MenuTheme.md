---
title: MenuTheme
slug: MenuTheme-class
---

一个 InheritedWidget，用于为此组件后代中由 [SubmenuButton]、[MenuBar] 或 [MenuAnchor] 组件创建的菜单定义配置。

此处指定的值会用于 [SubmenuButton] 中未被显式赋予非空值的菜单属性。

另请参阅：

- [MenuThemeData]，一个配置对象，保存此主题所使用的菜单属性。
- [MenuBarTheme]，为 [MenuBar] 组件执行相同的操作。
- [MenuBar]，一个管理 [MenuItemButton] 的组件。
- [MenuAnchor]，一个创建带子菜单区域的组件。
- [MenuItemButton]，菜单栏菜单中可选择的一个条目组件。
- [SubmenuButton]，在 [MenuBar] 菜单中指定一个带级联子菜单的条目组件。

## 构造函数

### new

```dart
const MenuTheme({
  super.key,
  required MenuThemeData data,
  required super.child,
})
```

创建一个常量主题，用于控制由 [SubmenuButton] 或 [MenuAnchor] 组件创建的菜单的配置。

## 静态方法

### of

```dart
MenuThemeData of(BuildContext context)
```

返回包含给定 context 的、此类最近的 [data] 值实例。如果没有祖先组件，则返回 [ThemeData.menuTheme]。

典型用法如下：

```dart
MenuThemeData theme = MenuTheme.of(context);
```

## 实例属性

### data

此组件后代中 [MenuBar] 和 [MenuItemButton] 的属性。
