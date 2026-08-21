---
title: MenuThemeData
slug: MenuThemeData-class
---

定义由 [SubmenuButton]、[MenuBar] 或 [MenuAnchor] 组件创建的子菜单的配置。

后代组件使用 [MenuTheme.of] 获取当前的 [MenuThemeData] 对象。

通常，[MenuThemeData] 会通过 [ThemeData.menuTheme] 作为整体 [Theme] 的一部分来指定。此外，也可以使用 [MenuTheme] 为其自身的组件子树进行配置。

[MenuThemeData] 的所有属性默认均为 `null`。如果这些属性中有为 null 的，菜单栏会为其提供自己的默认值。

另请参阅：

- [ThemeData]，描述应用程序的整体主题。
- [MenuBarThemeData]，描述 [MenuBar] 组件中菜单栏自身的主题。

## 构造函数

### new

```dart
const MenuThemeData({
  MenuStyle? style,
  WidgetStateProperty<Widget?>? submenuIcon,
})
```

创建一组用于配置 [MenuTheme] 的 const 属性。

## 静态方法

### lerp

```dart
MenuThemeData? lerp(MenuThemeData? a, MenuThemeData? b, double t)
```

在两个菜单按钮主题之间进行线性插值。

## 实例属性

### style

[SubmenuButton] 菜单的 [MenuStyle]。

[MenuStyle] 中未设置的值，会为该属性使用菜单的默认值。

### submenuIcon

如果提供了此组件，它将替换默认的 [SubmenuButton] 箭头图标。

在以下状态下会解析取值：

- [WidgetState.disabled]。
- [WidgetState.hovered]。
- [WidgetState.focused]。
