---
title: ElevatedButtonThemeData
slug: ElevatedButtonThemeData-class
---

一个 [ButtonStyle]，在与 [ElevatedButtonTheme] 搭配使用，或作为整体 [Theme] 的 [ThemeData.elevatedButtonTheme] 使用时，会覆盖 [ElevatedButton] 的默认外观。

[style] 的属性会覆盖 [ElevatedButton] 的默认样式，即 [ElevatedButton.defaultStyleOf] 返回的 [ButtonStyle]。只有样式中非空的属性值，或解析后非空的 [WidgetStateProperty] 值才会被使用。

另请参阅：

- [ElevatedButtonTheme]，使用此类进行配置的主题。
- [ElevatedButton.defaultStyleOf]，返回文本按钮的默认 [ButtonStyle]。
- [ElevatedButton.styleFrom]，将简单的值转换为与 [ElevatedButton] 默认值一致的 [ButtonStyle]。
- [WidgetStateProperty.resolve]，根据一组 [WidgetState] 将某个 Material 状态属性“解析”为一个简单的值。
- [ThemeData.elevatedButtonTheme]，可用于覆盖整体 [Theme] 下所有 [ElevatedButton] 的默认 [ButtonStyle]。

## 构造函数

### new

```dart
const ElevatedButtonThemeData({ButtonStyle? style})
```

创建一个 [ElevatedButtonThemeData]。

[style] 可以为空。

## 静态方法

### lerp

```dart
ElevatedButtonThemeData? lerp(
  ElevatedButtonThemeData? a,
  ElevatedButtonThemeData? b,
  double t,
)
```

在两个凸起按钮主题之间做线性插值。

## 实例属性

### style

对 [ElevatedButton] 默认样式的覆盖。

非空的属性，或解析后非空的 [WidgetStateProperty] 值，会覆盖 [ElevatedButton.defaultStyleOf] 返回的 [ButtonStyle]。

如果 [style] 为空，则此主题不会覆盖任何内容。
