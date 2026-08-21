---
title: TextButtonThemeData
slug: TextButtonThemeData-class
---

当与 [TextButtonTheme] 或整个 [Theme] 的 [ThemeData.textButtonTheme] 搭配使用时，用于覆盖 [TextButton] 默认外观的 [ButtonStyle]。

[style] 的属性会覆盖 [TextButton] 的默认样式，即 [TextButton.defaultStyleOf] 返回的 [ButtonStyle]。仅使用样式中非空的属性值，或解析后非空的 [WidgetStateProperty] 值。

另请参阅：

- [TextButtonTheme]，使用此类进行配置的主题。
- [TextButton.defaultStyleOf]，返回文本按钮的默认 [ButtonStyle]。
- [TextButton.styleFrom]，将简单的取值转换为与 [TextButton] 默认值一致的 [ButtonStyle]。
- [WidgetStateProperty.resolve]，根据一组 [WidgetState] 将 Material 状态属性"解析"为一个简单的值。
- [ThemeData.textButtonTheme]，可用于覆盖整个 [Theme] 下 [TextButton] 的默认 [ButtonStyle]。

## 构造函数

### new

```dart
const TextButtonThemeData({ButtonStyle? style})
```

创建一个 [TextButtonThemeData]。

[style] 可以为 null。

## 静态方法

### lerp

```dart
TextButtonThemeData? lerp(
  TextButtonThemeData? a,
  TextButtonThemeData? b,
  double t,
)
```

在两个文本按钮主题之间做线性插值。

## 实例属性

### style

[TextButton] 默认样式的覆盖值。

非空属性或解析后非空的 [WidgetStateProperty] 值会覆盖 [TextButton.defaultStyleOf] 返回的 [ButtonStyle]。

如果 [style] 为 null，则此主题不覆盖任何内容。
