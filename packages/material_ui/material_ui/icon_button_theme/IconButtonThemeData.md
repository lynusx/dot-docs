---
title: IconButtonThemeData
slug: IconButtonThemeData-class
---

一个 [ButtonStyle],在与 [IconButton]、[IconButtonTheme] 或整体 [Theme] 的 [ThemeData.iconButtonTheme] 配合使用时,覆盖 [IconButton] 的默认外观。

只有当 [ThemeData.useMaterial3] 设为 true 时,[IconButton] 才会受 [IconButtonTheme] 和 [IconButtonThemeData] 影响;否则将使用 [IconTheme]。

[style] 的属性会覆盖 [IconButton] 的默认样式。只有该样式中非 null 的属性值,或解析后为非 null 的 [WidgetStateProperty] 值,才会被使用。

另请参阅:

- [IconButtonTheme],使用此类进行配置的主题。
- [IconButton.styleFrom],将简单的值转换为与 [IconButton] 默认值一致的 [ButtonStyle]。
- [WidgetStateProperty.resolve],根据一组 [WidgetState] 将 Material 状态属性"解析"为一个简单的值。
- [ThemeData.iconButtonTheme],可用于覆盖整体 [Theme] 下 [IconButton] 的默认 [ButtonStyle]。

## 构造函数

### new

```dart
const IconButtonThemeData({ButtonStyle? style})
```

创建一个 [IconButtonThemeData]。

[style] 可以为 null。

## 静态方法

### lerp

```dart
IconButtonThemeData? lerp(
  IconButtonThemeData? a,
  IconButtonThemeData? b,
  double t,
)
```

在两个图标按钮主题之间进行线性插值。

## 实例属性

### style

当 [ThemeData.useMaterial3] 设为 true 时,覆盖 [IconButton] 的默认样式。

非 null 的属性,或解析后为非 null 的 [WidgetStateProperty] 值,会覆盖 [IconButton] 中的默认 [ButtonStyle]。

如果 [style] 为 null,则此主题不会覆盖任何内容。
