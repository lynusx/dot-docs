---
title: ThemeExtension
slug: ThemeExtension-class
---

一个接口，用于为 [ThemeData] 对象定义自定义扩展内容。

在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=8-szcYzFVao) 上了解更多关于 [ThemeExtension] 的信息。

通常用于自定义颜色。使用时，请继承 [ThemeExtension]，定义若干字段（例如若干 [Color]），并实现 [copyWith] 和 [lerp] 方法。后者会确保在切换主题时属性能够平滑过渡。

<callout-box>

此示例展示了如何创建并使用一个定义了两种颜色的 [ThemeExtension] 子类。

{@macro material_ui.dartpad_guide}

{@example /example/lib/theme/theme_extension.1.dart#body}

</callout-box>

## 构造函数

### new

```dart
const ThemeExtension()
```

为子类启用 const 构造函数。

## 实例属性

### type

无设置器
此扩展的类型。

## 实例方法

### copyWith

```dart
ThemeExtension<T> copyWith()
```

创建此主题扩展的一份副本，并用给定的非空参数值替换相应字段。

### lerp

```dart
ThemeExtension<T> lerp(covariant ThemeExtension<T>? other, double t)
```

与另一个 [ThemeExtension] 对象做线性插值。

{@macro dart.ui.shadow.lerp}
