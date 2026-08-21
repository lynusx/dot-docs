---
title: MenuBarTheme
slug: MenuBarTheme-class
---

一个继承组件，为该组件后代中的 [MenuBar] 组件定义配置。

此类定义 [MenuBar] 组件自身的视觉属性，但不包括其子菜单的视觉属性——子菜单的属性由 [MenuTheme] 或 [MenuButtonTheme] 定义。

此处指定的值会用于 [MenuBar] 那些没有被显式赋予非空值的属性。

另请参阅：

- [MenuStyle]，一个保存菜单各项属性的配置对象，此主题用它来定义这些属性。
- [MenuTheme]，为 [SubmenuButton] 或 [MenuAnchor] 创建的菜单执行相同的操作。
- [MenuButtonTheme]，为菜单内的 [MenuItemButton] 执行相同的操作。
- [SubmenuButton]，一个管理子菜单、使用这些属性的按钮。
- [MenuBar]，一个创建可以使用 [SubmenuButton] 的菜单栏的组件。

## 构造函数

### new

```dart
const MenuBarTheme({
  super.key,
  required MenuBarThemeData data,
  required super.child,
})
```

创建一个主题，用于控制其组件子树中 [MenuBar] 和 [MenuItemButton] 的配置。

## 静态方法

### of

```dart
MenuBarThemeData of(BuildContext context)
```

返回包含给定 context 的、此类 [data] 值最近的实例。如果没有祖先节点，则返回 [ThemeData.menuBarTheme]。

典型用法如下：

```dart
MenuBarThemeData theme = MenuBarTheme.of(context);
```

## 实例属性

### data

为此组件后代中的 [MenuBar] 设置的属性。
