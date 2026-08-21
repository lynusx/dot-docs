---
title: ProgressIndicatorThemeData
slug: ProgressIndicatorThemeData-class
---

覆盖后代 [ProgressIndicator] 组件视觉属性的默认值。

后代组件使用 [ProgressIndicatorTheme.of] 获取当前的 [ProgressIndicatorThemeData] 对象。[ProgressIndicatorThemeData] 的实例可通过 [ProgressIndicatorThemeData.copyWith] 进行自定义。

[ProgressIndicatorThemeData] 通常作为整体 [Theme] 的一部分，通过 [ThemeData.progressIndicatorTheme] 指定。

另请参阅：

- [ProgressIndicatorTheme]，一个将主题向下传播到其子树的 [InheritedWidget]。
- [ThemeData.progressIndicatorTheme]，描述了应用 [ThemeData] 中所有进度指示器的默认值。

## 构造函数

### new

```dart
const ProgressIndicatorThemeData({
  Color? color,
  Color? linearTrackColor,
  double? linearMinHeight,
  Color? circularTrackColor,
  Color? refreshBackgroundColor,
  BorderRadiusGeometry? borderRadius,
  Color? stopIndicatorColor,
  double? stopIndicatorRadius,
  double? strokeWidth,
  double? strokeAlign,
  StrokeCap? strokeCap,
  BoxConstraints? constraints,
  double? trackGap,
  EdgeInsetsGeometry? circularTrackPadding,
  bool? year2023,
  AnimationController? controller,
})
```

创建一组用于配置 [ProgressIndicator] 组件的属性。

## 静态方法

### lerp

```dart
ProgressIndicatorThemeData? lerp(
  ProgressIndicatorThemeData? a,
  ProgressIndicatorThemeData? b,
  double t,
)
```

在两个进度指示器主题之间进行线性插值。

如果两个参数都为 null，则返回 null。

## 实例属性

### borderRadius

覆盖 [ProgressIndicator] 的圆角半径。

### circularTrackColor

{@macro material_ui.CircularProgressIndicator.trackColor}

### circularTrackPadding

覆盖 [CircularProgressIndicator] 的内边距。

### color

[ProgressIndicator] 指示器的颜色。

如果为 null，将使用环境 [ThemeData.colorScheme] 的 [ColorScheme.primary]。

另请参阅：

- [ProgressIndicator.color]，为特定进度指示器指定指示器颜色。
- [ProgressIndicator.valueColor]，将指示器颜色指定为一个带动画的颜色。

### constraints

覆盖 [CircularProgressIndicator] 的约束。

### controller

为后代 [CircularProgressIndicator] 和 [LinearProgressIndicator] 组件定义默认的 [AnimationController]。

如果某个后代进度指示器的 `controller` 属性为 null，将使用此控制器驱动其不确定态动画。这样可以让单个控制器同步多个指示器的动画。

如果此属性也为 null，进度指示器会创建并管理自己内部的 [AnimationController]。

### linearMinHeight

{@macro material_ui.LinearProgressIndicator.minHeight}

### linearTrackColor

{@macro material_ui.LinearProgressIndicator.trackColor}

### refreshBackgroundColor

{@macro material_ui.RefreshProgressIndicator.backgroundColor}

### stopIndicatorColor

覆盖 [LinearProgressIndicator] 的停止指示器颜色。

如果 [LinearProgressIndicator.year2023] 为 true，或 [ThemeData.useMaterial3] 为 false，则不会绘制停止指示器。

### stopIndicatorRadius

覆盖 [LinearProgressIndicator] 的停止指示器半径。

如果 [LinearProgressIndicator.year2023] 为 true，或 [ThemeData.useMaterial3] 为 false，则不会绘制停止指示器。

### strokeAlign

覆盖 [CircularProgressIndicator] 的描边对齐方式。

### strokeCap

覆盖 [CircularProgressIndicator] 的描边端点样式。

### strokeWidth

覆盖 [CircularProgressIndicator] 的描边宽度。

### trackGap

覆盖活动指示器与背景轨道之间的间隙。

如果 [CircularProgressIndicator.year2023] 为 true，或 [ThemeData.useMaterial3] 为 false，则不会绘制轨道间隙。

如果 [LinearProgressIndicator.year2023] 为 true，或 [ThemeData.useMaterial3] 为 false，则不会绘制轨道间隙。

### year2023

覆盖 [CircularProgressIndicator.year2023] 和 [LinearProgressIndicator.year2023] 属性。

当此值为 true 时，[CircularProgressIndicator] 和 [LinearProgressIndicator] 将使用 2023 版的 Material Design 3 外观。默认值为 true。

如果设置为 false，[CircularProgressIndicator] 和 [LinearProgressIndicator] 将使用 2023 年 12 月引入的最新 Material Design 3 外观。

如果 [ThemeData.useMaterial3] 为 false，则忽略此属性。

## 实例方法

### copyWith

```dart
ProgressIndicatorThemeData copyWith({
  Color? color,
  Color? linearTrackColor,
  double? linearMinHeight,
  Color? circularTrackColor,
  Color? refreshBackgroundColor,
  BorderRadiusGeometry? borderRadius,
  Color? stopIndicatorColor,
  double? stopIndicatorRadius,
  double? strokeWidth,
  double? strokeAlign,
  StrokeCap? strokeCap,
  BoxConstraints? constraints,
  double? trackGap,
  EdgeInsetsGeometry? circularTrackPadding,
  bool? year2023,
  AnimationController? controller,
})
```

创建此对象的一个副本，并将给定字段替换为新值。
