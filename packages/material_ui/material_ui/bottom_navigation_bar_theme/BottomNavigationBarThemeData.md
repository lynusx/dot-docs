---
title: BottomNavigationBarThemeData
slug: BottomNavigationBarThemeData-class
---

为后代 [BottomNavigationBar] 组件定义默认属性值。

后代组件使用 [BottomNavigationBarTheme.of] 获取当前的 [BottomNavigationBarThemeData] 对象。可以使用 [BottomNavigationBarThemeData.copyWith] 自定义 [BottomNavigationBarThemeData] 实例。

通常通过 [ThemeData.bottomNavigationBarTheme] 将 [BottomNavigationBarThemeData] 指定为整体 [Theme] 的一部分。

[BottomNavigationBarThemeData] 的所有属性默认均为 `null`。为空时，[BottomNavigationBar] 的 build 方法会提供默认值。

另请参阅：

- [ThemeData]，描述应用的整体主题信息。

## 构造函数

### new

```dart
const BottomNavigationBarThemeData({
  Color? backgroundColor,
  double? elevation,
  IconThemeData? selectedIconTheme,
  IconThemeData? unselectedIconTheme,
  Color? selectedItemColor,
  Color? unselectedItemColor,
  TextStyle? selectedLabelStyle,
  TextStyle? unselectedLabelStyle,
  bool? showSelectedLabels,
  bool? showUnselectedLabels,
  BottomNavigationBarType? type,
  bool? enableFeedback,
  BottomNavigationBarLandscapeLayout? landscapeLayout,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
})
```

创建一个可用于 [ThemeData.bottomNavigationBarTheme] 的主题。

## 静态方法

### lerp

```dart
BottomNavigationBarThemeData lerp(
  BottomNavigationBarThemeData? a,
  BottomNavigationBarThemeData? b,
  double t,
)
```

在两个 [BottomNavigationBarThemeData] 之间线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

[BottomNavigationBar] 自身的颜色。

参见 [BottomNavigationBar.backgroundColor]。

### elevation

[BottomNavigationBar] 的 z 坐标。

参见 [BottomNavigationBar.elevation]。

### enableFeedback

如果指定，定义 [BottomNavigationBar] 的 feedback 属性。

如果提供了 [BottomNavigationBar.enableFeedback]，则忽略 [enableFeedback]。

### landscapeLayout

如果非空，则覆盖 [BottomNavigationBar.landscapeLayout] 属性。

### mouseCursor

如果指定，则覆盖 [BottomNavigationBar.mouseCursor] 的默认值。

### selectedIconTheme

当前选中的 [BottomNavigationBarItem.icon] 中图标的大小、不透明度和颜色。

如果组件上的 [BottomNavigationBar.selectedIconTheme] 非空，则会使用组件上完整的 [IconThemeData]，而不是此 [selectedIconTheme]。

参见 [BottomNavigationBar.selectedIconTheme]。

### selectedItemColor

选中的 [BottomNavigationBarItem.icon] 和 [BottomNavigationBarItem.label] 的颜色。

参见 [BottomNavigationBar.selectedItemColor]。

### selectedLabelStyle

[BottomNavigationBarItem] 标签被选中时的 [TextStyle]。

参见 [BottomNavigationBar.selectedLabelStyle]。

### showSelectedLabels

是否为选中的 [BottomNavigationBarItem] 显示标签。

参见 [BottomNavigationBar.showSelectedLabels]。

### showUnselectedLabels

是否为未选中的 [BottomNavigationBarItem] 显示标签。

参见 [BottomNavigationBar.showUnselectedLabels]。

### type

定义 [BottomNavigationBar] 的布局和行为。

参见 [BottomNavigationBar.type]。

### unselectedIconTheme

当前未选中的 [BottomNavigationBarItem.icon] 中图标的大小、不透明度和颜色。

如果组件上的 [BottomNavigationBar.unselectedIconTheme] 非空，则会使用组件上完整的 [IconThemeData]，而不是此 [unselectedIconTheme]。

参见 [BottomNavigationBar.unselectedIconTheme]。

### unselectedItemColor

未选中的 [BottomNavigationBarItem.icon] 和 [BottomNavigationBarItem.label] 的颜色。

参见 [BottomNavigationBar.unselectedItemColor]。

### unselectedLabelStyle

[BottomNavigationBarItem] 标签未被选中时的 [TextStyle]。

参见 [BottomNavigationBar.unselectedLabelStyle]。

## 实例方法

### copyWith

```dart
BottomNavigationBarThemeData copyWith({
  Color? backgroundColor,
  double? elevation,
  IconThemeData? selectedIconTheme,
  IconThemeData? unselectedIconTheme,
  Color? selectedItemColor,
  Color? unselectedItemColor,
  TextStyle? selectedLabelStyle,
  TextStyle? unselectedLabelStyle,
  bool? showSelectedLabels,
  bool? showUnselectedLabels,
  BottomNavigationBarType? type,
  bool? enableFeedback,
  BottomNavigationBarLandscapeLayout? landscapeLayout,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
})
```

创建此对象的一个副本，并用给定字段的新值替换原有值。
