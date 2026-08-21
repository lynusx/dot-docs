---
title: MenuBarThemeData
slug: MenuBarThemeData-class
---

一个数据类，[MenuBarTheme] 用它来定义 [MenuBar] 组件的视觉属性。

此类定义的是 [MenuBar] 组件自身的视觉属性，而非其子菜单的视觉属性。子菜单的属性由 [MenuThemeData] 或 [MenuButtonThemeData] 定义。

后代组件通过 [MenuBarTheme.of] 获取当前的 [MenuBarThemeData] 对象。

通常，[MenuBarThemeData] 会通过 [ThemeData.menuBarTheme] 作为整体 [Theme] 的一部分来指定。此外，也可以使用 [MenuTheme] 为自己的组件子树单独配置。

所有 [MenuBarThemeData] 属性默认均为 `null`。如果其中任意属性为 null，菜单栏会提供自己的默认值。

另请参阅：

- [MenuThemeData]，描述 [MenuBar] 子菜单的主题。
- [MenuButtonThemeData]，描述菜单中 [MenuItemButton] 的主题。
- [ThemeData]，描述应用的整体主题。

## 构造函数

### new

```dart
const MenuBarThemeData({MenuStyle? style})
```

创建一组用于配置 [MenuTheme] 的常量属性。

## 静态方法

### lerp

```dart
MenuBarThemeData? lerp(
  MenuBarThemeData? a,
  MenuBarThemeData? b,
  double t,
)
```

在两个 [MenuBar] 主题之间进行线性插值。
