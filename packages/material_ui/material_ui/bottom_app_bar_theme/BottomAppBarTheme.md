---
title: BottomAppBarTheme
slug: BottomAppBarTheme-class
---

为后代 [BottomAppBar] 组件定义默认属性值。

后代组件通过 [BottomAppBarTheme.of] 获取当前的 [BottomAppBarThemeData] 对象。可以使用 [BottomAppBarThemeData.copyWith] 自定义 [BottomAppBarThemeData] 实例。

通常通过 [ThemeData.bottomAppBarTheme] 将 [BottomAppBarThemeData] 指定为整体 [Theme] 的一部分。

[BottomAppBarTheme] 的所有属性默认都是 `null`。为 null 时，由 [BottomAppBar] 的构造函数提供默认值。

另请参阅：

- [ThemeData]：描述应用整体主题信息。

## 构造函数

### new

```dart
const BottomAppBarTheme({
  super.key,
  Color? color,
  double? elevation,
  NotchedShape? shape,
  double? height,
  Color? surfaceTintColor,
  Color? shadowColor,
  EdgeInsetsGeometry? padding,
  BottomAppBarThemeData? data,
  Widget? child,
})
```

创建一个可用于 [ThemeData.bottomAppBarTheme] 的主题。

## 静态方法

### lerp

```dart
BottomAppBarTheme lerp(
  BottomAppBarTheme? a,
  BottomAppBarTheme? b,
  double t,
)
```

在两个底部应用栏主题之间做线性插值。

{@macro dart.ui.shadow.lerp}

此方法已过时，将在未来版本中弃用：请改用 [BottomAppBarThemeData.lerp]。

### of

```dart
BottomAppBarThemeData of(BuildContext context)
```

根据构建上下文返回最近的 [BottomAppBarThemeData] 实例。

## 实例属性

### color

no setter
重写 [BottomAppBar.color] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [BottomAppBarThemeData.color] 属性。

### data

no setter
用于所有后代 [BottomAppBar] 组件的属性集合。

### elevation

no setter
重写 [BottomAppBar.elevation] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [BottomAppBarThemeData.elevation] 属性。

### height

no setter
重写 [BottomAppBar.height] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [BottomAppBarThemeData.height] 属性。

### padding

no setter
重写 [BottomAppBar.padding] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [BottomAppBarThemeData.padding] 属性。

### shadowColor

no setter
重写 [BottomAppBar.shadowColor] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [BottomAppBarThemeData.shadowColor] 属性。

### shape

no setter
重写 [BottomAppBar.shape] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [BottomAppBarThemeData.shape] 属性。

### surfaceTintColor

no setter
重写 [BottomAppBar.surfaceTintColor] 的默认值。

此属性已过时，将在未来版本中弃用：请改用 [data] 中的 [BottomAppBarThemeData.surfaceTintColor] 属性。

如果为 null，[BottomAppBar] 不会显示叠加颜色。

详见 [Material.surfaceTintColor]。

## 实例方法

### copyWith

```dart
BottomAppBarTheme copyWith({
  Color? color,
  double? elevation,
  NotchedShape? shape,
  double? height,
  Color? surfaceTintColor,
  Color? shadowColor,
  EdgeInsetsGeometry? padding,
})
```

创建此对象的一份副本，并用给定字段的新值替换原值。

此方法已过时，将在未来版本中弃用：请改用 [BottomAppBarThemeData.copyWith] 方法。
</content>
