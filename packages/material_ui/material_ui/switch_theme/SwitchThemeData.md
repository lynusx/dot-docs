---
title: SwitchThemeData
slug: SwitchThemeData-class
---

定义后代 [Switch] 组件的默认属性值。

后代组件通过 [SwitchTheme.of] 获取当前的 [SwitchThemeData] 对象。[SwitchThemeData] 的实例可以通过 [SwitchThemeData.copyWith] 进行自定义。

通常，[SwitchThemeData] 会通过 [ThemeData.switchTheme] 作为整体 [Theme] 的一部分指定。

[SwitchThemeData] 的所有属性默认均为 `null`。当为 null 时，如果 [ThemeData] 中存在对应的值，[Switch] 会使用这些值，否则会基于整体 [Theme] 的 colorScheme 提供自己的默认值。详情请参阅 [Switch] 各个属性的说明。

另请参阅：

- [ThemeData]，描述应用程序的整体主题信息。

## 构造函数

### new

```dart
const SwitchThemeData({
  WidgetStateProperty<Color?>? thumbColor,
  WidgetStateProperty<Color?>? trackColor,
  WidgetStateProperty<Color?>? trackOutlineColor,
  WidgetStateProperty<double?>? trackOutlineWidth,
  MaterialTapTargetSize? materialTapTargetSize,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  WidgetStateProperty<Icon?>? thumbIcon,
  EdgeInsetsGeometry? padding,
})
```

创建一个可用于 [ThemeData.switchTheme] 的主题。

## 静态方法

### lerp

```dart
SwitchThemeData lerp(
  SwitchThemeData? a,
  SwitchThemeData? b,
  double t,
)
```

在两个 [SwitchThemeData] 之间进行线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### materialTapTargetSize

{@macro material_ui.switch.materialTapTargetSize}

如果指定，会覆盖 [Switch.materialTapTargetSize] 的默认值。

### mouseCursor

{@macro material_ui.switch.mouseCursor}

如果指定，会覆盖 [Switch.mouseCursor] 的默认值。

### overlayColor

{@macro material_ui.switch.overlayColor}

如果指定，会覆盖 [Switch.overlayColor] 的默认值。

### padding

如果指定，会覆盖 [Switch.padding] 的默认值。

### splashRadius

{@macro material_ui.switch.splashRadius}

如果指定，会覆盖 [Switch.splashRadius] 的默认值。

### thumbColor

{@macro material_ui.switch.thumbColor}

如果指定，会覆盖 [Switch.thumbColor] 的默认值。

### thumbIcon

{@macro material_ui.switch.thumbIcon}

它会被 [Switch.thumbIcon] 覆盖。

### trackColor

{@macro material_ui.switch.trackColor}

如果指定，会覆盖 [Switch.trackColor] 的默认值。

### trackOutlineColor

{@macro material_ui.switch.trackOutlineColor}

如果指定，会覆盖 [Switch.trackOutlineColor] 的默认值。

### trackOutlineWidth

{@macro material_ui.switch.trackOutlineWidth}

如果指定，会覆盖 [Switch.trackOutlineWidth] 的默认值。

## 实例方法

### copyWith

```dart
SwitchThemeData copyWith({
  WidgetStateProperty<Color?>? thumbColor,
  WidgetStateProperty<Color?>? trackColor,
  WidgetStateProperty<Color?>? trackOutlineColor,
  WidgetStateProperty<double?>? trackOutlineWidth,
  MaterialTapTargetSize? materialTapTargetSize,
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  WidgetStateProperty<Icon?>? thumbIcon,
  EdgeInsetsGeometry? padding,
})
```

创建此对象的一个副本，并用给定的新值替换指定字段。
