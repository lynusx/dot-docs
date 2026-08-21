---
title: RadioThemeData
slug: RadioThemeData-class
---

定义后代 [Radio] 组件的默认属性值。

后代组件通过 [RadioTheme.of] 获取当前的 [RadioThemeData] 对象。[RadioThemeData] 的实例可以通过 [RadioThemeData.copyWith] 进行自定义。

通常，[RadioThemeData] 会通过 [ThemeData.radioTheme] 作为整体 [Theme] 的一部分指定。

[RadioThemeData] 的所有属性默认均为 `null`。当为 null 时，如果 [ThemeData] 中存在对应的值，[Radio] 会使用这些值，否则会基于整体 [Theme] 的 colorScheme 提供自己的默认值。详情请参阅 [Radio] 各个属性的说明。

另请参阅：

- [ThemeData]，描述应用程序的整体主题信息。
- [RadioTheme]，后代组件借此获取 [RadioThemeData]。

## 构造函数

### new

```dart
const RadioThemeData({
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  WidgetStateProperty<Color?>? fillColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  MaterialTapTargetSize? materialTapTargetSize,
  VisualDensity? visualDensity,
  WidgetStateProperty<Color?>? backgroundColor,
  BorderSide? side,
  WidgetStateProperty<double?>? innerRadius,
})
```

创建一个可用于 [ThemeData.radioTheme] 的主题。

## 静态方法

### lerp

```dart
RadioThemeData lerp(RadioThemeData? a, RadioThemeData? b, double t)
```

在两个 [RadioThemeData] 之间进行线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

{@macro material_ui.Radio.backgroundColor}

如果指定，会覆盖 [Radio.backgroundColor] 的默认值。默认值在所有状态下均为透明。

### fillColor

{@macro material_ui.radio.fillColor}

如果指定，会覆盖 [Radio.fillColor] 的默认值。

### innerRadius

{@macro material_ui.Radio.innerRadius}

如果指定，会覆盖 [Radio.innerRadius] 的默认值。默认值在所有状态下均为 `4.5`。

### materialTapTargetSize

{@macro material_ui.radio.materialTapTargetSize}

如果指定，会覆盖 [Radio.materialTapTargetSize] 的默认值。默认值为 [ThemeData.materialTapTargetSize] 的取值。

### mouseCursor

{@macro flutter.widget.RawRadio.mouseCursor}

如果指定，会覆盖 [Radio.mouseCursor] 的默认值。默认值为 [WidgetStateMouseCursor.clickable]。

### overlayColor

{@macro material_ui.radio.overlayColor}

如果指定，会覆盖 [Radio.overlayColor] 的默认值。

### side

{@macro material_ui.Radio.side}

如果指定，会覆盖 [Radio.side] 的默认值。默认值是一条使用填充颜色的边框。

### splashRadius

{@macro material_ui.radio.splashRadius}

如果指定，会覆盖 [Radio.splashRadius] 的默认值。默认值为 [kRadialReactionRadius]。

### visualDensity

{@macro material_ui.radio.visualDensity}

如果指定，会覆盖 [Radio.visualDensity] 的默认值。默认值为 [ThemeData.visualDensity] 的取值。

## 实例方法

### copyWith

```dart
RadioThemeData copyWith({
  WidgetStateProperty<MouseCursor?>? mouseCursor,
  WidgetStateProperty<Color?>? fillColor,
  WidgetStateProperty<Color?>? overlayColor,
  double? splashRadius,
  MaterialTapTargetSize? materialTapTargetSize,
  VisualDensity? visualDensity,
  WidgetStateProperty<Color?>? backgroundColor,
  BorderSide? side,
  WidgetStateProperty<double?>? innerRadius,
})
```

创建此对象的一个副本，并用给定的新值替换指定字段。
