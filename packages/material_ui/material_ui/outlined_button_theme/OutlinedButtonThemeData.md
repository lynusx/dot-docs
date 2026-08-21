---
title: OutlinedButtonThemeData
slug: OutlinedButtonThemeData-class
---

与 [OutlinedButtonTheme] 或整体 [Theme] 的 [ThemeData.outlinedButtonTheme] 配合使用时，用于覆盖 [OutlinedButton] 默认外观的 [ButtonStyle]。

[style] 的属性会覆盖 [OutlinedButton] 的默认样式，即 [OutlinedButton.defaultStyleOf] 返回的 [ButtonStyle]。只有样式中非空的属性值，或解析后非空的 [WidgetStateProperty] 值才会被使用。

另请参阅：

- [OutlinedButtonTheme]，使用此类进行配置的主题。
- [OutlinedButton.defaultStyleOf]，返回轮廓按钮的默认 [ButtonStyle]。
- [OutlinedButton.styleFrom]，将简单的值转换为与 [OutlinedButton] 默认值保持一致的 [ButtonStyle]。
- [WidgetStateProperty.resolve]，根据一组 [WidgetState] 将 material 状态属性"解析"为一个简单的值。
- [ThemeData.outlinedButtonTheme]，可用于覆盖整体 [Theme] 下 [OutlinedButton] 的默认 [ButtonStyle]。

## 构造函数

### new

```dart
const OutlinedButtonThemeData({ButtonStyle? style})
```

创建一个 [OutlinedButtonThemeData]。

[style] 可以为空。

## 静态方法

### lerp

```dart
OutlinedButtonThemeData? lerp(
  OutlinedButtonThemeData? a,
  OutlinedButtonThemeData? b,
  double t,
)
```

在两个轮廓按钮主题之间进行线性插值。

## 实例属性

### style

对 [OutlinedButton] 默认样式的覆盖。

非空属性或解析后非空的 [WidgetStateProperty] 值会覆盖 [OutlinedButton.defaultStyleOf] 返回的 [ButtonStyle]。

如果 [style] 为空，则此主题不会覆盖任何内容。
