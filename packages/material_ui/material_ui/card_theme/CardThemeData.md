---
title: CardThemeData
slug: CardThemeData-class
---

为后代 [Card] 组件定义默认属性值。

后代组件通过 `CardTheme.of(context)` 获取当前的 [CardThemeData] 对象。可以用 [CardThemeData.copyWith] 自定义 [CardThemeData] 实例。

通常使用 [ThemeData.cardTheme] 将 [CardThemeData] 指定为整体 [Theme] 的一部分。

所有 [CardThemeData] 属性默认均为 `null`。当为 null 时，[Card] 会使用 [ThemeData] 中的值（如果存在），否则会提供自己的默认值。详见各个 [Card] 属性的说明。

另请参阅：

- [ThemeData]，用于描述应用程序的整体主题信息。

## 构造函数

### new

```dart
const CardThemeData({
  Clip? clipBehavior,
  Color? color,
  Color? shadowColor,
  Color? surfaceTintColor,
  double? elevation,
  EdgeInsetsGeometry? margin,
  ShapeBorder? shape,
})
```

创建一个可用于 [ThemeData.cardTheme] 的主题。

[elevation] 必须为 null 或非负数。

## 静态方法

### lerp

```dart
CardThemeData lerp(CardThemeData? a, CardThemeData? b, double t)
```

在两个 Card 主题之间进行线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### clipBehavior

覆盖 [Card.clipBehavior] 的默认值。

### color

覆盖 [Card.color] 的默认值。

### elevation

覆盖 [Card.elevation] 的默认值。

### margin

覆盖 [Card.margin] 的默认值。

### shadowColor

覆盖 [Card.shadowColor] 的默认值。

### shape

覆盖 [Card.shape] 的默认值。

### surfaceTintColor

覆盖 [Card.surfaceTintColor] 的默认值。

## 实例方法

### copyWith

```dart
CardThemeData copyWith({
  Clip? clipBehavior,
  Color? color,
  Color? shadowColor,
  Color? surfaceTintColor,
  double? elevation,
  EdgeInsetsGeometry? margin,
  ShapeBorder? shape,
})
```

创建此对象的副本，并用给定的字段值替换原有值。
