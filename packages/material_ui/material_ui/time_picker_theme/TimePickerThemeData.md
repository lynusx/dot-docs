---
title: TimePickerThemeData
slug: TimePickerThemeData-class
---

定义使用 [showTimePicker] 显示的组件的视觉属性。

后代组件通过 [TimePickerTheme.of] 获取当前的 [TimePickerThemeData] 对象。可以使用 [TimePickerThemeData.copyWith] 自定义 [TimePickerThemeData] 实例。

通常，[TimePickerThemeData] 会通过 [ThemeData.timePickerTheme] 作为整体 [Theme] 的一部分来指定。

所有 [TimePickerThemeData] 属性默认均为 `null`。当为 null 时，[showTimePicker] 会提供自己的默认值。

另请参阅：

- [ThemeData]，描述应用整体主题信息的类。
- [TimePickerTheme]，描述时间选择器主题实际配置的类。

## 构造函数

### new

```dart
const TimePickerThemeData({
  Color? backgroundColor,
  ButtonStyle? cancelButtonStyle,
  ButtonStyle? confirmButtonStyle,
  BorderSide? dayPeriodBorderSide,
  Color? _dayPeriodColor,
  OutlinedBorder? dayPeriodShape,
  Color? dayPeriodTextColor,
  TextStyle? dayPeriodTextStyle,
  Color? dialBackgroundColor,
  Color? dialHandColor,
  Color? dialTextColor,
  TextStyle? dialTextStyle,
  double? elevation,
  Color? entryModeIconColor,
  TextStyle? helpTextStyle,
  Color? hourMinuteColor,
  ShapeBorder? hourMinuteShape,
  Color? hourMinuteTextColor,
  TextStyle? hourMinuteTextStyle,
  Object? inputDecorationTheme,
  EdgeInsetsGeometry? padding,
  ShapeBorder? shape,
  WidgetStateProperty<Color?>? timeSelectorSeparatorColor,
  WidgetStateProperty<TextStyle?>? timeSelectorSeparatorTextStyle,
})
```

创建一个可用于 [TimePickerTheme] 或 [ThemeData.timePickerTheme] 的主题。

## 静态方法

### lerp

```dart
TimePickerThemeData lerp(
  TimePickerThemeData? a,
  TimePickerThemeData? b,
  double t,
)
```

在两个时间选择器主题之间进行线性插值。

{@macro dart.ui.shadow.lerp}

## 实例属性

### backgroundColor

时间选择器的背景颜色。

如果为 null，时间选择器默认使用整体主题的 [ColorScheme.surfaceContainerHigh]。

### cancelButtonStyle

[TimePickerDialog] 取消按钮的样式。

### confirmButtonStyle

[TimePickerDialog] 确认（OK）按钮的样式。

### dayPeriodBorderSide

上午/下午时段控件轮廓线的颜色和粗细。

如果为 null，时间选择器默认使用：

```dart
BorderSide(
  color: Color.alphaBlend(
    Theme.of(context).colorScheme.onSurface.withValues(alpha: 0.38),
    Theme.of(context).colorScheme.surface,
  ),
),
```

### dayPeriodColor

无设置器
AM/PM 切换控件的背景颜色。

如果 [dayPeriodColor] 是 [WidgetStateColor]，则实际生效的背景颜色可能取决于 [WidgetState.selected] 状态，即该分段是否被选中。

默认情况下，如果分段被选中，则在整体主题的明暗模式为 [Brightness.light] 时使用整体主题的 `ColorScheme.primary.withValues(alpha: 0.12)`，为 [Brightness.dark] 时使用 `ColorScheme.primary.withValues(alpha: 0.24)`。如果分段未被选中，则使用 [Colors.transparent]，以便显示出 [Dialog] 的颜色。

### dayPeriodShape

时间选择器所使用的上午/下午时段控件的形状。

如果为 null，时间选择器默认使用：

```dart
const RoundedRectangleBorder(
  borderRadius: BorderRadius.all(Radius.circular(4.0)),
  side: BorderSide(),
)
```

### dayPeriodTextColor

表示上午/下午的时段文本颜色。

如果 [dayPeriodTextColor] 是 [WidgetStateColor]，则实际生效的文本颜色可能取决于 [WidgetState.selected] 状态，即该文本是否被选中。

默认情况下，文本被选中时使用整体主题的 [ColorScheme.primary] 颜色，未被选中时使用 `ColorScheme.onSurface.withOpacity(0.60)`。

### dayPeriodTextStyle

用于配置时段控件的 [TextStyle]。

如果为 null，时间选择器默认使用整体主题的 [TextTheme.titleMedium]。

### dialBackgroundColor

当输入模式为 [TimePickerEntryMode.dial] 或 [TimePickerEntryMode.dialOnly] 时，时间选择器表盘的背景颜色。

如果为 null 且 [ThemeData.useMaterial3] 为 true，时间选择器表盘背景颜色默认使用 [ColorScheme.surfaceContainerHighest] 颜色。

如果为 null 且 [ThemeData.useMaterial3] 为 false，时间选择器表盘背景颜色在整体主题明暗模式为 [Brightness.light] 时默认使用不透明度为 0.08 的 [ColorScheme.onSurface] 颜色，为 [Brightness.dark] 时默认使用不透明度为 0.12 的 [ColorScheme.onSurface] 颜色。

### dialHandColor

当输入模式为 [TimePickerEntryMode.dial] 或 [TimePickerEntryMode.dialOnly] 时，时间选择器表盘指针的颜色。

如果为 null，时间选择器默认使用整体主题的 [ColorScheme.primary]。

### dialTextColor

表示具体小时和分钟的表盘文本颜色。

如果 [dialTextColor] 是 [WidgetStateColor]，则实际生效的文本颜色可能取决于 [WidgetState.selected] 状态，即该文本是否被选中。

如果此颜色为 null，则表盘的文本颜色基于主题的 [ThemeData.colorScheme]。

### dialTextStyle

时间选择表盘上数字所使用的 [TextStyle]。

如果 [dialTextStyle] 的 [TextStyle.color] 是 [WidgetStateColor]，则实际生效的文本颜色可能取决于 [WidgetState.selected] 状态，即该文本是否被选中。

如果此样式为 null，则表盘的文本样式基于主题的 [ThemeData.textTheme]。

### elevation

时间选择器对话框的 Material 层级高度。

### entryModeIconColor

输入模式 [IconButton] 的颜色。

如果为 null，时间选择器默认使用：

```dart
Theme.of(context).colorScheme.onSurface.withValues(
  alpha: Theme.of(context).colorScheme.brightness == Brightness.dark
    ? 1.0
    : 0.6,
)
```

### helpTextStyle

用于配置头部帮助文本的 [TextStyle]。

如果为 null，时间选择器默认使用整体主题的 [TextTheme.labelSmall]。

### hourMinuteColor

小时和分钟头部分段的背景颜色。

如果 [hourMinuteColor] 是 [WidgetStateColor]，则实际生效的背景颜色可能取决于 [WidgetState.selected] 状态，即该分段是否被选中。

默认情况下，如果分段被选中，则在整体主题的明暗模式为 [Brightness.light] 时使用整体主题的 `ColorScheme.primary.withValues(alpha: 0.12)`，为 [Brightness.dark] 时使用 `ColorScheme.primary.withValues(alpha: 0.24)`。如果分段未被选中，则使用整体主题的 `ColorScheme.onSurface.withValues(alpha: 0.12)`。

### hourMinuteShape

时间选择器所使用的小时和分钟控件的形状。

如果为 null，时间选择器默认使用 `RoundedRectangleBorder(borderRadius: BorderRadius.all(Radius.circular(4.0)))`。

### hourMinuteTextColor

表示小时和分钟的头部文本颜色。

如果 [hourMinuteTextColor] 是 [WidgetStateColor]，则实际生效的文本颜色可能取决于 [WidgetState.selected] 状态，即该文本是否被选中。

默认情况下，文本被选中时使用整体主题的 [ColorScheme.primary] 颜色，未被选中时使用 [ColorScheme.onSurface]。

### hourMinuteTextStyle

用于配置小时/分钟控件的 [TextStyle]。

如果为 null 且输入模式为 [TimePickerEntryMode.dial]，时间选择器默认使用整体主题的 [TextTheme.displayLarge]，并搭配 [hourMinuteTextColor] 的值。

如果为 null 且输入模式为 [TimePickerEntryMode.input]，时间选择器默认使用整体主题的 [TextTheme.displayMedium]，并搭配 [hourMinuteTextColor] 的值。

如果为 null 且 [ThemeData.useMaterial3] 为 false，时间选择器默认使用整体主题的 [TextTheme.displayMedium]。

### inputDecorationTheme

无设置器
时间选择器中 [TextField] 的输入装饰主题。

如果为 null，时间选择器会提供自己的默认值。

### padding

当输入模式为 [TimePickerEntryMode.dial] 或 [TimePickerEntryMode.dialOnly] 时，时间选择器对话框周围的内边距。

### shape

时间选择器所呈现的 [Dialog] 的形状。

如果为 null，时间选择器默认使用 `RoundedRectangleBorder(borderRadius: BorderRadius.all(Radius.circular(4.0)))`。

### timeSelectorSeparatorColor

小时和分钟控件之间时间选择分隔符的颜色。

如果为 null，时间选择器默认使用整体主题的 [ColorScheme.onSurface]。

如果为 null 且 [ThemeData.useMaterial3] 为 false，则默认使用 [hourMinuteTextColor] 的值。

### timeSelectorSeparatorTextStyle

用于配置小时和分钟控件之间时间选择分隔符的文本样式。

如果为 null，时间选择器默认使用整体主题的 [TextTheme.displayLarge]。

如果为 null 且 [ThemeData.useMaterial3] 为 false，则默认使用 [hourMinuteTextStyle] 的值。

## 实例方法

### copyWith

```dart
TimePickerThemeData copyWith({
  Color? backgroundColor,
  ButtonStyle? cancelButtonStyle,
  ButtonStyle? confirmButtonStyle,
  ButtonStyle? dayPeriodButtonStyle,
  BorderSide? dayPeriodBorderSide,
  Color? dayPeriodColor,
  OutlinedBorder? dayPeriodShape,
  Color? dayPeriodTextColor,
  TextStyle? dayPeriodTextStyle,
  Color? dialBackgroundColor,
  Color? dialHandColor,
  Color? dialTextColor,
  TextStyle? dialTextStyle,
  double? elevation,
  Color? entryModeIconColor,
  TextStyle? helpTextStyle,
  Color? hourMinuteColor,
  ShapeBorder? hourMinuteShape,
  Color? hourMinuteTextColor,
  TextStyle? hourMinuteTextStyle,
  InputDecorationTheme? inputDecorationTheme,
  EdgeInsetsGeometry? padding,
  ShapeBorder? shape,
  WidgetStateProperty<Color?>? timeSelectorSeparatorColor,
  WidgetStateProperty<TextStyle?>? timeSelectorSeparatorTextStyle,
})
```

创建此对象的副本，并将给定字段替换为新值。
