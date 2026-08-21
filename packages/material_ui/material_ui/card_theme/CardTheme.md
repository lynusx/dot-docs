---
title: CardTheme
slug: CardTheme-class
---

为后代 [Card] 组件定义默认属性值。

后代组件通过 [CardTheme.of] 获取当前的 [CardThemeData] 对象。可以用 [CardThemeData.copyWith] 自定义 [CardThemeData] 实例。

通常使用 [ThemeData.cardTheme] 将 [CardThemeData] 指定为整体 [Theme] 的一部分。

所有 [CardThemeData] 属性默认均为 `null`。当为 null 时，[Card] 会使用 [ThemeData] 中的值（如果存在），否则会提供自己的默认值。

另请参阅：

- [ThemeData]，用于描述应用程序的整体主题信息。

## 构造函数

### new

```dart
const CardTheme({
  super.key,
  Clip? clipBehavior,
  Color? color,
  Color? surfaceTintColor,
  Color? shadowColor,
  double? elevation,
  EdgeInsetsGeometry? margin,
  ShapeBorder? shape,
  CardThemeData? data,
  Widget? child,
})
```

创建一个可用于 [ThemeData.cardTheme] 的主题。

[elevation] 必须为 null 或非负数。

## 静态方法

### lerp

```dart
CardTheme lerp(CardTheme? a, CardTheme? b, double t)
```

在两个 Card 主题之间进行线性插值。

{@macro dart.ui.shadow.lerp}

此方法已过时，将在未来版本中弃用：请改用 [CardThemeData.lerp]。

### of

```dart
CardThemeData of(BuildContext context)
```

返回距离最近的 [CardTheme] 祖先的配置 [data]。

如果没有祖先，则返回 [ThemeData.cardTheme]。

典型用法如下：

```dart
CardThemeData theme = CardTheme.of(context);
```

## 实例属性

### clipBehavior

无设置器（no setter）
覆盖 [Card.clipBehavior] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [CardThemeData.clipBehavior] 属性。

### color

无设置器（no setter）
覆盖 [Card.color] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [CardThemeData.color] 属性。

### data

无设置器（no setter）
用于所有后代 [Card] 组件的属性。

### elevation

无设置器（no setter）
覆盖 [Card.elevation] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [CardThemeData.elevation] 属性。

### margin

无设置器（no setter）
覆盖 [Card.margin] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [CardThemeData.margin] 属性。

### shadowColor

无设置器（no setter）
覆盖 [Card.shadowColor] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [CardThemeData.shadowColor] 属性。

### shape

无设置器（no setter）
覆盖 [Card.shape] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [CardThemeData.shape] 属性。

### surfaceTintColor

无设置器（no setter）
覆盖 [Card.surfaceTintColor] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [CardThemeData.surfaceTintColor] 属性。

## 实例方法

### copyWith

```dart
CardTheme copyWith({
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

此方法已过时，将在未来版本中弃用：请改用 [CardThemeData.copyWith]。
