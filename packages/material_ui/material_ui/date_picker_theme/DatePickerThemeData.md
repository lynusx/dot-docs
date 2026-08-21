---
title: DatePickerThemeData
slug: DatePickerThemeData-class
---

覆盖子代 [DatePickerDialog] 组件视觉属性的默认值。

子代组件通过 [DatePickerTheme.of] 获取当前的 [DatePickerThemeData] 对象。可以使用 [DatePickerThemeData.copyWith] 自定义 [DatePickerThemeData] 实例。

通常会通过 [ThemeData.datePickerTheme] 将 [DatePickerTheme] 指定为整体 [Theme] 的一部分。

[DatePickerThemeData] 的所有属性默认均为 null。当属性为 null 时，[DatePickerDialog] 会计算自己的默认值，通常基于整体主题的 [ThemeData.colorScheme]、[ThemeData.textTheme] 和 [ThemeData.iconTheme]。

## 构造函数

### new

```dart
const DatePickerThemeData({
  Color? backgroundColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  ShapeBorder? shape,
  Color? headerBackgroundColor,
  Color? headerForegroundColor,
  TextStyle? headerHeadlineStyle,
  TextStyle? headerHelpStyle,
  TextStyle? weekdayStyle,
  TextStyle? dayStyle,
  WidgetStateProperty<Color?>? dayForegroundColor,
  WidgetStateProperty<Color?>? dayBackgroundColor,
  WidgetStateProperty<Color?>? dayOverlayColor,
  WidgetStateProperty<OutlinedBorder?>? dayShape,
  WidgetStateProperty<Color?>? todayForegroundColor,
  WidgetStateProperty<Color?>? todayBackgroundColor,
  BorderSide? todayBorder,
  TextStyle? yearStyle,
  WidgetStateProperty<Color?>? yearForegroundColor,
  WidgetStateProperty<Color?>? yearBackgroundColor,
  WidgetStateProperty<Color?>? yearOverlayColor,
  WidgetStateProperty<OutlinedBorder?>? yearShape,
  Color? rangePickerBackgroundColor,
  double? rangePickerElevation,
  Color? rangePickerShadowColor,
  Color? rangePickerSurfaceTintColor,
  ShapeBorder? rangePickerShape,
  Color? rangePickerHeaderBackgroundColor,
  Color? rangePickerHeaderForegroundColor,
  TextStyle? rangePickerHeaderHeadlineStyle,
  TextStyle? rangePickerHeaderHelpStyle,
  Color? rangeSelectionBackgroundColor,
  WidgetStateProperty<Color?>? rangeSelectionOverlayColor,
  Color? dividerColor,
  Object? inputDecorationTheme,
  ButtonStyle? cancelButtonStyle,
  ButtonStyle? confirmButtonStyle,
  Locale? locale,
  TextStyle? toggleButtonTextStyle,
  Color? subHeaderForegroundColor,
})
```

创建一个 [DatePickerThemeData]，可用于覆盖 [DatePickerTheme] 组件中的默认属性。

## 静态方法

### lerp

```dart
DatePickerThemeData lerp(
  DatePickerThemeData? a,
  DatePickerThemeData? b,
  double t,
)
```

在两个 [DatePickerThemeData] 之间进行线性插值。

## 实例属性

### backgroundColor

覆盖 [Dialog.backgroundColor] 的默认值。

### cancelButtonStyle

覆盖 [DatePickerDialog] 中取消按钮的默认样式。

### confirmButtonStyle

覆盖 [DatePickerDialog] 中确认（OK）按钮的默认样式。

### dayBackgroundColor

覆盖用于绘制日期选择器网格中日期标签背景的默认颜色。

此属性支持根据日期按钮的 [WidgetState] 使用不同的颜色，例如 `WidgetState.selected`、`WidgetState.hovered`、`WidgetState.focused` 和 `WidgetState.disabled`。

```dart
dayBackgroundColor: WidgetStateProperty.resolveWith((Set<WidgetState> states) {
  if (states.contains(WidgetState.selected)) {
    return Theme.of(context).colorScheme.primary;
  }
  return null; // 使用默认颜色。
})
```

另请参阅：

- [dayOverlayColor]：根据 [WidgetState] 在日期标签上应用叠加层。

### dayForegroundColor

覆盖用于绘制日期选择器网格中日期标签的默认颜色。

此属性将取代 [dayStyle] 中提供的颜色。

此属性支持根据日期按钮的 [WidgetState] 使用不同的颜色，例如 `WidgetState.selected`、`WidgetState.hovered`、`WidgetState.focused` 和 `WidgetState.disabled`。

```dart
dayBackgroundColor: WidgetStateProperty.resolveWith((Set<WidgetState> states) {
  if (states.contains(WidgetState.selected)) {
    return Theme.of(context).colorScheme.primary;
  }
  return null; // 使用默认颜色。
})
```

另请参阅：

- [dayOverlayColor]：根据 [WidgetState] 在日期标签上应用叠加层。

### dayOverlayColor

覆盖默认的高亮颜色，通常用于指示网格中的某一天处于聚焦、悬停或按下状态。

此属性支持根据日期按钮的 [WidgetState] 使用不同的颜色。叠加颜色通常会配合透明度使用，以形成悬停、聚焦和按下效果。

```dart
dayOverlayColor: WidgetStateProperty.resolveWith((Set<WidgetState> states) {
  if (states.contains(WidgetState.pressed)) {
    return Colors.blue.withValues(alpha: 0.12);
  }
  if (states.contains(WidgetState.hovered)) {
    return Colors.blue.withValues(alpha: 0.08);
  }
  if (states.contains(WidgetState.focused)) {
    return Colors.blue.withValues(alpha: 0.12);
  }
  return null; // 使用默认颜色。
})
```

### dayShape

覆盖用于绘制日期选择器网格中日期标签形状装饰的默认形状。

如果所选日期是当前日期，则会使用提供的形状与 [todayBackgroundColor] 的取值绘制日期标签的形状装饰，并使用 [todayBorder] 和 [todayForegroundColor] 的取值绘制边框。

如果所选日期不是当前日期，则会使用提供的形状与 [dayBackgroundColor] 的取值绘制日期标签的形状装饰。

<callout-box>

此示例演示如何使用 [dayShape]、[todayForegroundColor]、[todayBackgroundColor] 和 [todayBorder] 属性自定义日期选择器的形状装饰。

{@macro material_ui.dartpad_guide}

{@example /example/lib/date_picker/date_picker_theme_day_shape.0.dart#body}

</callout-box>

### dayStyle

覆盖日期选择器网格中每个日期标签使用的默认文本样式。

不会使用 [dayStyle] 中的 [TextStyle.color]，而是改用 [dayForegroundColor]。

### dividerColor

覆盖默认颜色，用于绘制对话框在纵向布局时标题文字下方的水平分隔线，以及在横向布局时的竖直分隔线。

### elevation

覆盖 [Dialog.elevation] 的默认值。

另请参阅：[Material.elevation]，其中说明了阴影高度（elevation）与组件阴影之间的关系。

### headerBackgroundColor

覆盖标题栏的默认背景填充色。

对话框的标题栏显示当前所选日期。

### headerForegroundColor

覆盖标题栏文本标签和图标使用的默认颜色。

对话框的标题栏显示当前所选日期。

此属性会取代 [headerHeadlineStyle] 和 [headerHelpStyle] 中的 [TextStyle.color] 属性。

### headerHeadlineStyle

覆盖标题栏的默认标题文本样式。

对话框的标题栏显示当前所选日期。

不会使用 [headerHeadlineStyle] 中的 [TextStyle.color]，而是改用 [headerForegroundColor]。

### headerHelpStyle

覆盖标题栏的默认帮助文本样式。

帮助文本（在 Material 规范中也称为"支持文本"）通常是标题栏顶部对用户的提示语（例如"选择日期"）。

不会使用 [headerHelpStyle] 中的 [TextStyle.color]，而是改用 [headerForegroundColor]。

另请参阅：[DatePickerDialog.helpText]，用于指定帮助文本。

### inputDecorationTheme

无设置器（setter）
覆盖 [InputDatePickerFormField] 的输入装饰主题。如果此属性为 null，则改用 [ThemeData.inputDecorationTheme]。

### locale

可以使用可选参数 [locale] 设置日期选择器的语言区域。默认为 [Localizations] 提供的周边环境语言区域。

### rangePickerBackgroundColor

覆盖 [DateRangePickerDialog] 的默认 [Scaffold.backgroundColor]。

### rangePickerElevation

覆盖全屏 [DateRangePickerDialog] 的默认阴影高度。

另请参阅：[Material.elevation]，其中说明了阴影高度与组件阴影之间的关系。

### rangePickerHeaderBackgroundColor

覆盖 [DateRangePickerDialog] 的默认背景填充色。

对话框的标题栏显示当前所选日期范围。

### rangePickerHeaderForegroundColor

覆盖全屏 [DateRangePickerDialog] 标题栏中文本标签和图标使用的默认颜色。

对话框的标题栏显示当前所选日期范围。

此属性会取代 [rangePickerHeaderHeadlineStyle] 或 [rangePickerHeaderHelpStyle] 提供的任何颜色。

### rangePickerHeaderHeadlineStyle

覆盖全屏 [DateRangePickerDialog] 标题栏中标题文本使用的默认文本样式。

对话框的标题栏显示当前所选日期范围。

不会使用 [rangePickerHeaderHeadlineStyle] 中的 [TextStyle.color]，而是改用 [rangePickerHeaderForegroundColor]。

### rangePickerHeaderHelpStyle

覆盖全屏 [DateRangePickerDialog] 标题栏中帮助文本使用的默认文本样式。

帮助文本（在 Material 规范中也称为"支持文本"）通常是标题栏顶部对用户的提示语（例如"选择日期"）。

不会使用 [rangePickerHeaderHelpStyle] 中的 [TextStyle.color]，而是改用 [rangePickerHeaderForegroundColor]。

另请参阅：[DateRangePickerDialog.helpText]，用于指定帮助文本。

### rangePickerShadowColor

覆盖全屏 [DateRangePickerDialog] 下方绘制阴影的颜色。

另请参阅：[Material.shadowColor]，其中说明了阴影的渲染方式。

### rangePickerShape

覆盖全屏 [DateRangePickerDialog] 的默认整体形状。

如果 [elevation] 大于零，则会显示阴影，且阴影的形状与对话框的形状一致。

[Material.surfaceTintColor]：其中说明了此颜色与 [elevation] 之间的关系。

### rangePickerSurfaceTintColor

覆盖应用于全屏 [DateRangePickerDialog] 的 [backgroundColor] 上表面色调叠加层的默认颜色，用于表示阴影高度。

不建议使用此属性。[Material 3 规范](https://m3.material.io/styles/color/the-color-system/color-roles)在其 [ColorScheme] 中引入了一套基于色调的表面和表面容器，提供了更高的灵活性。框架的目标是最终移除表面色调颜色。

另请参阅：[Material.surfaceTintColor]，其中说明了此颜色与 [elevation] 之间的关系。

### rangeSelectionBackgroundColor

覆盖用于绘制 [DateRangePickerDialog] 中开始日期与结束日期之间所选日期的默认背景色。

### rangeSelectionOverlayColor

覆盖默认的高亮颜色，通常用于指示 [DateRangePickerDialog] 所选范围内的某个日期处于聚焦、悬停或按下状态。

### shadowColor

覆盖 [Dialog.shadowColor] 的默认值。

另请参阅：[Material.shadowColor]，其中说明了阴影的渲染方式。

### shape

覆盖 [Dialog.shape] 的默认值。

如果 [elevation] 大于零，则会显示阴影，且阴影的形状与对话框的形状一致。

### subHeaderForegroundColor

覆盖子标题前景中文本标签和图标使用的默认颜色。

如果未指定颜色，此属性将用于 [toggleButtonTextStyle] 的 [TextStyle.color] 属性中。

### surfaceTintColor

覆盖 [Dialog.surfaceTintColor] 的默认值。

另请参阅：[Material.surfaceTintColor]，其中说明了此颜色与 [elevation]、[backgroundColor] 之间的关系。

### todayBackgroundColor

覆盖用于绘制日期选择器网格中 [DatePickerDialog.currentDate] 标签背景的默认颜色。

### todayBorder

覆盖用于绘制日期选择器网格中 [DatePickerDialog.currentDate] 标签的边框。

如果边框边（`BorderSide`）的 [BorderSide.color] 为透明（不透明度为 0），则改用 [todayForegroundColor]。否则，将按指定使用边框颜色。如果要完全省略边框，请将 [todayBorder] 设为 [BorderSide.none]。

<callout-box>

此示例演示如何使用 [dayShape]、[todayForegroundColor]、[todayBackgroundColor] 和 [todayBorder] 属性自定义日期选择器的形状装饰。

{@macro material_ui.dartpad_guide}

{@example /example/lib/date_picker/date_picker_theme_day_shape.0.dart#body}

</callout-box>

### todayForegroundColor

覆盖用于绘制对话框中 [CalendarDatePicker] 网格里 [DatePickerDialog.currentDate] 标签，以及 [YearPicker] 中对应年份的默认颜色。

此属性将取代 [dayStyle] 中提供的 [TextStyle.color]。

<callout-box>

此示例演示如何使用 [dayShape]、[todayForegroundColor]、[todayBackgroundColor] 和 [todayBorder] 属性自定义日期选择器的形状装饰。

{@macro material_ui.dartpad_guide}

{@example /example/lib/date_picker/date_picker_theme_day_shape.0.dart#body}

</callout-box>

### toggleButtonTextStyle

覆盖切换模式按钮文本使用的默认文本样式。

如果未指定 [TextStyle.color]，将使用 [subHeaderForegroundColor]。

### weekdayStyle

覆盖日期选择器网格顶部星期标签行使用的默认文本样式。

### yearBackgroundColor

覆盖用于绘制日期选择器年份选择器中年份标签背景的默认颜色。

### yearForegroundColor

覆盖用于绘制日期选择器年份选择器中年份标签的默认颜色。

此属性将取代 [yearStyle] 中提供的颜色。

### yearOverlayColor

覆盖默认的高亮颜色，通常用于指示年份选择器中的某个年份处于聚焦、悬停或按下状态。

### yearShape

覆盖用于绘制年份选择器列表中年份标签形状装饰的默认形状。

如果所选年份是当前年份，则会使用提供的形状与 [todayBackgroundColor] 的取值绘制年份标签的形状装饰，并使用 [todayBorder] 和 [todayForegroundColor] 的取值绘制边框。

如果所选年份不是当前年份，则会使用提供的形状与 [yearBackgroundColor] 的取值绘制年份标签的形状装饰。

### yearStyle

覆盖用于绘制日期选择器年份选择器中每个年份条目的默认文本样式。

不会使用 [yearStyle] 中的 [TextStyle.color]，而是改用 [yearForegroundColor]。

## 实例方法

### copyWith

```dart
DatePickerThemeData copyWith({
  Color? backgroundColor,
  double? elevation,
  Color? shadowColor,
  Color? surfaceTintColor,
  ShapeBorder? shape,
  Color? headerBackgroundColor,
  Color? headerForegroundColor,
  TextStyle? headerHeadlineStyle,
  TextStyle? headerHelpStyle,
  TextStyle? weekdayStyle,
  TextStyle? dayStyle,
  WidgetStateProperty<Color?>? dayForegroundColor,
  WidgetStateProperty<Color?>? dayBackgroundColor,
  WidgetStateProperty<Color?>? dayOverlayColor,
  WidgetStateProperty<OutlinedBorder?>? dayShape,
  WidgetStateProperty<Color?>? todayForegroundColor,
  WidgetStateProperty<Color?>? todayBackgroundColor,
  BorderSide? todayBorder,
  TextStyle? yearStyle,
  WidgetStateProperty<Color?>? yearForegroundColor,
  WidgetStateProperty<Color?>? yearBackgroundColor,
  WidgetStateProperty<Color?>? yearOverlayColor,
  WidgetStateProperty<OutlinedBorder?>? yearShape,
  Color? rangePickerBackgroundColor,
  double? rangePickerElevation,
  Color? rangePickerShadowColor,
  Color? rangePickerSurfaceTintColor,
  ShapeBorder? rangePickerShape,
  Color? rangePickerHeaderBackgroundColor,
  Color? rangePickerHeaderForegroundColor,
  TextStyle? rangePickerHeaderHeadlineStyle,
  TextStyle? rangePickerHeaderHelpStyle,
  Color? rangeSelectionBackgroundColor,
  WidgetStateProperty<Color?>? rangeSelectionOverlayColor,
  Color? dividerColor,
  InputDecorationTheme? inputDecorationTheme,
  ButtonStyle? cancelButtonStyle,
  ButtonStyle? confirmButtonStyle,
  Locale? locale,
  TextStyle? toggleButtonTextStyle,
  Color? subHeaderForegroundColor,
})
```

创建此对象的一个副本，并将指定字段替换为新值。
