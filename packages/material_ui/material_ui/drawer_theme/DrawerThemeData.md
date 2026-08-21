---
title: DrawerThemeData
slug: DrawerThemeData-class
---

为后代 [Drawer] 组件定义默认属性值。

后代组件使用 [DrawerTheme.of] 获取当前的 [DrawerThemeData] 对象。可以通过 [DrawerThemeData.copyWith] 自定义 [DrawerThemeData] 实例。

通常，[DrawerThemeData] 会通过 [ThemeData.drawerTheme] 作为整体 [Theme] 的一部分来指定。

[DrawerThemeData] 的所有属性默认均为 `null`。

另请参阅：

- [DrawerTheme]，一个 [InheritedWidget]，将主题沿其子树向下传播。
- [ThemeData]，描述应用程序的整体主题信息，可以通过 [ThemeData.drawerTheme] 自定义抽屉。

## 构造函数

### new

```dart
const DrawerThemeData({
  Color? backgroundColor,
  Color? scrimColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  ShapeBorder? shape,
  ShapeBorder? endShape,
  double? width,
  Clip? clipBehavior,
})
```

创建一个可用于 [ThemeData.drawerTheme] 和 [DrawerTheme] 的主题。

## 静态方法

### lerp

```dart
DrawerThemeData? lerp(
  DrawerThemeData? a,
  DrawerThemeData? b,
  double t,
)
```

在两个抽屉主题之间进行线性插值。

如果两个参数均为 null，则返回 null。

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

覆盖 [Drawer.backgroundColor] 的默认值。

### clipBehavior

覆盖 [Drawer.clipBehavior] 的默认值。

### elevation

覆盖 [Drawer.elevation] 的默认值。

### endShape

覆盖末端抽屉的 [Drawer.shape] 默认值。

### scrimColor

覆盖 [DrawerController.scrimColor] 的默认值。

### shadowColor

覆盖 [Drawer.shadowColor] 的默认值。

### shape

覆盖 [Drawer.shape] 的默认值。

### surfaceTintColor

覆盖 [Drawer.surfaceTintColor] 的默认值。

### width

覆盖 [Drawer.width] 的默认值。

## 实例方法

### copyWith

```dart
DrawerThemeData copyWith({
  Color? backgroundColor,
  Color? scrimColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  ShapeBorder? shape,
  ShapeBorder? endShape,
  double? width,
  Clip? clipBehavior,
})
```

创建此对象的一个副本，并将给定字段替换为新值。
