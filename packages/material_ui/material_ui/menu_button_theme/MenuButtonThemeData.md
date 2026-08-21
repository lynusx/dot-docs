---
title: MenuButtonThemeData
slug: MenuButtonThemeData-class
---

一个覆盖 [SubmenuButton] 和 [MenuItemButton] 默认外观的 [ButtonStyle] 主题。

后代组件使用 [MenuButtonTheme.of] 获取当前的 [MenuButtonThemeData] 对象。

[MenuButtonThemeData] 通常作为整体 [Theme] 的一部分，通过 [ThemeData.menuButtonTheme] 指定。

[style] 的属性会覆盖 [MenuItemButton] 和 [SubmenuButton] 的默认样式，即 [MenuItemButton.defaultStyleOf] 和 [SubmenuButton.defaultStyleOf] 返回的 [ButtonStyle]。仅使用样式中非空的属性值，或解析后非空的 [WidgetStateProperty] 值。

另请参阅：

- [MenuButtonTheme]，使用此类进行配置的主题。
- [MenuTheme]，用于配置这些按钮所在菜单外观的主题。
- [MenuItemButton.defaultStyleOf] 和 [SubmenuButton.defaultStyleOf]，返回菜单按钮的默认 [ButtonStyle]。
- [MenuItemButton.styleFrom] 和 [SubmenuButton.styleFrom]，将简单的值转换为与各自默认样式一致的 [ButtonStyle]。
- [WidgetStateProperty.resolve]，根据一组 [WidgetState] 将 Material 状态属性“解析”为一个简单的值。
- [ThemeData.menuButtonTheme]，可用于覆盖整体 [Theme] 下 [MenuItemButton] 和 [SubmenuButton] 的默认 [ButtonStyle]。
- [MenuAnchor]，一个承载级联菜单的组件。
- [MenuBar]，一个定义承载级联菜单的按钮菜单栏的组件。

## 构造函数

### new

```dart
const MenuButtonThemeData({ButtonStyle? style})
```

创建一个 [MenuButtonThemeData]。

[style] 可以为 null。

## 静态方法

### lerp

```dart
MenuButtonThemeData? lerp(
  MenuButtonThemeData? a,
  MenuButtonThemeData? b,
  double t,
)
```

在两个菜单按钮主题之间进行线性插值。

## 实例属性

### style

覆盖 [SubmenuButton] 和 [MenuItemButton] 的默认样式。

非空的属性值，或解析后非空的 [WidgetStateProperty] 值，会覆盖 [SubmenuButton.defaultStyleOf] 或 [MenuItemButton.defaultStyleOf] 返回的 [ButtonStyle]。

如果 [style] 为 null，则此主题不会覆盖任何内容。
