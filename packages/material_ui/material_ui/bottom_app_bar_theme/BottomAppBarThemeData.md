---
title: BottomAppBarThemeData
slug: BottomAppBarThemeData-class
---

为后代 [BottomAppBar] 组件定义默认属性值。

后代组件通过 [BottomAppBarTheme.of] 获取当前的 [BottomAppBarThemeData] 对象。可以使用 [BottomAppBarThemeData.copyWith] 自定义 [BottomAppBarThemeData] 实例。

通常通过 [ThemeData.bottomAppBarTheme] 将 [BottomAppBarThemeData] 指定为整体 [Theme] 的一部分。

[BottomAppBarThemeData] 的所有属性默认都是 `null`。为 null 时，如果 [ThemeData] 中存在相应的值，[BottomAppBar] 会使用这些值，否则会提供自己的默认值。详见各个 [BottomAppBar] 属性的说明。

另请参阅：

- [BottomAppBar]：此主题所配置的组件。
- [ThemeData]：描述应用整体主题信息。

## 构造函数

### new

```dart
const BottomAppBarThemeData({
  Color? color,
  double? elevation,
  NotchedShape? shape,
  double? height,
  Color? surfaceTintColor,
  Color? shadowColor,
  EdgeInsetsGeometry? padding,
})
```

创建一个可用于 [ThemeData.bottomAppBarTheme] 的底部应用栏主题。

## 静态方法

### lerp

```dart
BottomAppBarThemeData lerp(
  BottomAppBarThemeData? a,
  BottomAppBarThemeData? b,
  double t,
)
```

在两个底部应用栏主题之间做线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### color

重写 [BottomAppBar.color] 的默认值。

### elevation

重写 [BottomAppBar.elevation] 的默认值。

### height

重写 [BottomAppBar.height] 的默认值。

### padding

重写 [BottomAppBar.padding] 的默认值。

### shadowColor

重写 [BottomAppBar.shadowColor] 的默认值。

### shape

重写 [BottomAppBar.shape] 的默认值。

### surfaceTintColor

重写 [BottomAppBar.surfaceTintColor] 的默认值。

如果为 null，[BottomAppBar] 不会显示叠加颜色。

详见 [Material.surfaceTintColor]。

## 实例方法

### copyWith

```dart
BottomAppBarThemeData copyWith({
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
</content>
