---
title: MenuButtonTheme
slug: MenuButtonTheme-class
---

覆盖其 [MenuItemButton] 和 [SubmenuButton] 后代的默认 [ButtonStyle]。

另请参阅：

- [MenuButtonThemeData]，用于配置此主题。
- [MenuTheme]，用于配置菜单本身外观的主题。
- [MenuItemButton.defaultStyleOf] 和 [SubmenuButton.defaultStyleOf]，返回菜单按钮的默认 [ButtonStyle]。
- [MenuItemButton.styleFrom] 和 [SubmenuButton.styleFrom]，将简单的值转换为与各自默认样式一致的 [ButtonStyle]。
- [ThemeData.menuButtonTheme]，可用于覆盖整体 [Theme] 下 [MenuItemButton] 和 [SubmenuButton] 的默认 [ButtonStyle]。

## 构造函数

### new

```dart
const MenuButtonTheme({
  super.key,
  required MenuButtonThemeData data,
  required super.child,
})
```

创建一个 [MenuButtonTheme]。

## 静态方法

### of

```dart
MenuButtonThemeData of(BuildContext context)
```

包含给定 context 的、此类最近的实例。

如果没有外层的 [MenuButtonTheme] 组件，则使用 [ThemeData.menuButtonTheme]。

典型用法如下：

```dart
MenuButtonThemeData theme = MenuButtonTheme.of(context);
```

## 实例属性

### data

此主题的配置。
