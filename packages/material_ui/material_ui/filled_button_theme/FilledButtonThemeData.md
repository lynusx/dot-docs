---
title: FilledButtonThemeData
slug: FilledButtonThemeData-class
---

一个 [ButtonStyle]，在与 [FilledButtonTheme] 或整体 [Theme] 的 [ThemeData.filledButtonTheme] 配合使用时，用于覆盖 [FilledButton] 的默认外观。

[style] 的属性会覆盖 [FilledButton] 的默认样式，即 [FilledButton.defaultStyleOf] 返回的 [ButtonStyle]。仅会使用该样式中非空的属性值，或解析后得到的非空 [WidgetStateProperty] 值。

另请参阅：

- [FilledButtonTheme]：使用此类配置的主题。
- [FilledButton.defaultStyleOf]：返回文本按钮的默认 [ButtonStyle]。
- [FilledButton.styleFrom]：将简单的值转换为与 [FilledButton] 默认样式一致的 [ButtonStyle]。
- [WidgetStateProperty.resolve]：根据一组 [WidgetState] 将某个 Material 状态属性"解析"为一个简单的值。
- [ThemeData.filledButtonTheme]：可用于覆盖整体 [Theme] 下 [FilledButton] 的默认 [ButtonStyle]。

## 构造函数

### new

```dart
const FilledButtonThemeData({ButtonStyle? style})
```

创建一个 [FilledButtonThemeData]。

[style] 可以为 null。

## 静态方法

### lerp

```dart
FilledButtonThemeData? lerp(
  FilledButtonThemeData? a,
  FilledButtonThemeData? b,
  double t,
)
```

在两个填充按钮（filled button）主题之间进行线性插值。

## 实例属性

### style

覆盖 [FilledButton] 的默认样式。

非空的属性值，或解析后得到的非空 [WidgetStateProperty] 值，会覆盖 [FilledButton.defaultStyleOf] 返回的 [ButtonStyle]。

如果 [style] 为 null，则此主题不会覆盖任何内容。
