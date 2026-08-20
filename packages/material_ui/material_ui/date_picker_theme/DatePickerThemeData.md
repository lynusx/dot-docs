---
title: DatePickerThemeData
slug: DatePickerThemeData-class
---

Overrides the default values of visual properties for descendant [DatePickerDialog] widgets.

Descendant widgets obtain the current [DatePickerThemeData] object with [DatePickerTheme.of]. Instances of [DatePickerThemeData] can be customized with [DatePickerThemeData.copyWith].

Typically a [DatePickerTheme] is specified as part of the overall [Theme] with [ThemeData.datePickerTheme].

All [DatePickerThemeData] properties are null by default. When null, the [DatePickerDialog] computes its own default values, typically based on the overall theme's [ThemeData.colorScheme], [ThemeData.textTheme], and [ThemeData.iconTheme].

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

Creates a [DatePickerThemeData] that can be used to override default properties in a [DatePickerTheme] widget.

## 静态方法

### lerp

```dart
DatePickerThemeData lerp(
  DatePickerThemeData? a,
  DatePickerThemeData? b,
  double t,
)
```

Linearly interpolates between two [DatePickerThemeData].

## 实例属性

### backgroundColor

Overrides the default value of [Dialog.backgroundColor].

### cancelButtonStyle

Overrides the default style of the cancel button of a [DatePickerDialog].

### confirmButtonStyle

Overrides the default style of the confirm (OK) button of a [DatePickerDialog].

### dayBackgroundColor

Overrides the default color used to paint the background of the day labels in the grid of the date picker.

This supports different colors based on the [WidgetState]s of the day button, such as `WidgetState.selected`, `WidgetState.hovered`, `WidgetState.focused`, and `WidgetState.disabled`.

```dart
dayBackgroundColor: WidgetStateProperty.resolveWith((Set<WidgetState> states) {
  if (states.contains(WidgetState.selected)) {
    return Theme.of(context).colorScheme.primary;
  }
  return null; // Use the default color.
})
```

See also:

- [dayOverlayColor] which applies an overlay over the day labels depending on the [WidgetState].

### dayForegroundColor

Overrides the default color used to paint the day labels in the grid of the date picker.

This will be used instead of the color provided in [dayStyle].

This supports different colors based on the [WidgetState]s of the day button, such as `WidgetState.selected`, `WidgetState.hovered`, `WidgetState.focused`, and `WidgetState.disabled`.

```dart
dayBackgroundColor: WidgetStateProperty.resolveWith((Set<WidgetState> states) {
  if (states.contains(WidgetState.selected)) {
    return Theme.of(context).colorScheme.primary;
  }
  return null; // Use the default color.
})
```

See also:

- [dayOverlayColor] which applies an overlay over the day labels depending on the [WidgetState].

### dayOverlayColor

Overrides the default highlight color that's typically used to indicate that a day in the grid is focused, hovered, or pressed.

This supports different colors based on the [WidgetState]s of the day button. The overlay color is usually used with an opacity to create hover, focus, and press effects.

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
  return null; // Use the default color.
})
```

### dayShape

Overrides the default shape used to paint the shape decoration of the day labels in the grid of the date picker.

If the selected day is the current day, the provided shape with the value of [todayBackgroundColor] is used to paint the shape decoration of the day label and the value of [todayBorder] and [todayForegroundColor] is used to paint the border.

If the selected day is not the current day, the provided shape with the value of [dayBackgroundColor] is used to paint the shape decoration of the day label.

<callout-box>

This sample demonstrates how to customize the day selector shape decoration using the [dayShape], [todayForegroundColor], [todayBackgroundColor], and [todayBorder] properties.

{@macro material_ui.dartpad_guide}

{@example /example/lib/date_picker/date_picker_theme_day_shape.0.dart#body}

</callout-box>

### dayStyle

Overrides the default text style used for each individual day label in the grid of the date picker.

The [TextStyle.color] of the [dayStyle] is not used, [dayForegroundColor] is used instead.

### dividerColor

Overrides the default color used to paint the horizontal divider below the header text when dialog is in portrait orientation and vertical divider when the dialog is in landscape orientation.

### elevation

Overrides the default value of [Dialog.elevation].

See also: [Material.elevation], which explains how elevation is related to a component's shadow.

### headerBackgroundColor

Overrides the header's default background fill color.

The dialog's header displays the currently selected date.

### headerForegroundColor

Overrides the header's default color used for text labels and icons.

The dialog's header displays the currently selected date.

This is used instead of the [TextStyle.color] property of [headerHeadlineStyle] and [headerHelpStyle].

### headerHeadlineStyle

Overrides the header's default headline text style.

The dialog's header displays the currently selected date.

The [TextStyle.color] of the [headerHeadlineStyle] is not used, [headerForegroundColor] is used instead.

### headerHelpStyle

Overrides the header's default help text style.

The help text (also referred to as "supporting text" in the Material spec) is usually a prompt to the user at the top of the header (i.e. 'Select date').

The [TextStyle.color] of the [headerHelpStyle] is not used, [headerForegroundColor] is used instead.

See also: [DatePickerDialog.helpText], which specifies the help text.

### inputDecorationTheme

no setter
Overrides the [InputDatePickerFormField]'s input decoration theme. If this is null, [ThemeData.inputDecorationTheme] is used instead.

### locale

An optional [locale] argument can be used to set the locale for the date picker. It defaults to the ambient locale provided by [Localizations].

### rangePickerBackgroundColor

Overrides the default [Scaffold.backgroundColor] for [DateRangePickerDialog].

### rangePickerElevation

Overrides the default elevation of the full screen [DateRangePickerDialog].

See also: [Material.elevation], which explains how elevation is related to a component's shadow.

### rangePickerHeaderBackgroundColor

Overrides the default background fill color for [DateRangePickerDialog].

The dialog's header displays the currently selected date range.

### rangePickerHeaderForegroundColor

Overrides the default color used for text labels and icons in the header of a full screen [DateRangePickerDialog]

The dialog's header displays the currently selected date range.

This is used instead of any colors provided by [rangePickerHeaderHeadlineStyle] or [rangePickerHeaderHelpStyle].

### rangePickerHeaderHeadlineStyle

Overrides the default text style used for the headline text in the header of a full screen [DateRangePickerDialog].

The dialog's header displays the currently selected date range.

The [TextStyle.color] of [rangePickerHeaderHeadlineStyle] is not used, [rangePickerHeaderForegroundColor] is used instead.

### rangePickerHeaderHelpStyle

Overrides the default text style used for the help text of the header of a full screen [DateRangePickerDialog].

The help text (also referred to as "supporting text" in the Material spec) is usually a prompt to the user at the top of the header (i.e. 'Select date').

The [TextStyle.color] of the [rangePickerHeaderHelpStyle] is not used, [rangePickerHeaderForegroundColor] is used instead.

See also: [DateRangePickerDialog.helpText], which specifies the help text.

### rangePickerShadowColor

Overrides the color of the shadow painted below a full screen [DateRangePickerDialog].

See also: [Material.shadowColor], which explains how the shadow is rendered.

### rangePickerShape

Overrides the default overall shape of a full screen [DateRangePickerDialog].

If [elevation] is greater than zero then a shadow is shown and the shadow's shape mirrors the shape of the dialog.

[Material.surfaceTintColor], which explains how this color is related to [elevation].

### rangePickerSurfaceTintColor

Overrides the default color of the surface tint overlay applied to the [backgroundColor] of a full screen [DateRangePickerDialog]'s to indicate elevation.

This is not recommended for use. [Material 3 spec](https://m3.material.io/styles/color/the-color-system/color-roles) introduced a set of tone-based surfaces and surface containers in its [ColorScheme], which provide more flexibility. The intention is to eventually remove surface tint color from the framework.

See also: [Material.surfaceTintColor], which explains how this color is related to [elevation].

### rangeSelectionBackgroundColor

Overrides the default background color used to paint days selected between the start and end dates in a [DateRangePickerDialog].

### rangeSelectionOverlayColor

Overrides the default highlight color that's typically used to indicate that a date in the selected range of a [DateRangePickerDialog] is focused, hovered, or pressed.

### shadowColor

Overrides the default value of [Dialog.shadowColor].

See also: [Material.shadowColor], which explains how the shadow is rendered.

### shape

Overrides the default value of [Dialog.shape].

If [elevation] is greater than zero then a shadow is shown and the shadow's shape mirrors the shape of the dialog.

### subHeaderForegroundColor

Overrides the default color used for text labels and icons of sub header foreground.

This is used in [TextStyle.color] property of [toggleButtonTextStyle] if no color is given.

### surfaceTintColor

Overrides the default value of [Dialog.surfaceTintColor].

See also: [Material.surfaceTintColor], which explains how this color is related to [elevation] and [backgroundColor].

### todayBackgroundColor

Overrides the default color used to paint the background of the [DatePickerDialog.currentDate] label in the grid of the date picker.

### todayBorder

Overrides the border used to paint the [DatePickerDialog.currentDate] label in the grid of the date picker.

If the border side's [BorderSide.color] is transparent (has 0 opacity), [todayForegroundColor] is used instead. Otherwise, the border's color is used as specified. To omit the border entirely, set [todayBorder] to [BorderSide.none].

<callout-box>

This sample demonstrates how to customize the day selector shape decoration using the [dayShape], [todayForegroundColor], [todayBackgroundColor], and [todayBorder] properties.

{@macro material_ui.dartpad_guide}

{@example /example/lib/date_picker/date_picker_theme_day_shape.0.dart#body}

</callout-box>

### todayForegroundColor

Overrides the default color used to paint the [DatePickerDialog.currentDate] label in the grid of the dialog's [CalendarDatePicker] and the corresponding year in the dialog's [YearPicker].

This will be used instead of the [TextStyle.color] provided in [dayStyle].

<callout-box>

This sample demonstrates how to customize the day selector shape decoration using the [dayShape], [todayForegroundColor], [todayBackgroundColor], and [todayBorder] properties.

{@macro material_ui.dartpad_guide}

{@example /example/lib/date_picker/date_picker_theme_day_shape.0.dart#body}

</callout-box>

### toggleButtonTextStyle

Overrides the default text style used for the text of toggle mode button.

If no [TextStyle.color] is given, [subHeaderForegroundColor] will be used.

### weekdayStyle

Overrides the default text style used for the row of weekday labels at the top of the date picker grid.

### yearBackgroundColor

Overrides the default color used to paint the background of the year labels in the year selector of the of the date picker.

### yearForegroundColor

Overrides the default color used to paint the year labels in the year selector of the date picker.

This will be used instead of the color provided in [yearStyle].

### yearOverlayColor

Overrides the default highlight color that's typically used to indicate that a year in the year selector is focused, hovered, or pressed.

### yearShape

Overrides the default shape used to paint the shape decoration of the year labels in the list of the year picker.

If the selected year is the current year, the provided shape with the value of [todayBackgroundColor] is used to paint the shape decoration of the year label and the value of [todayBorder] and [todayForegroundColor] is used to paint the border.

If the selected year is not the current year, the provided shape with the value of [yearBackgroundColor] is used to paint the shape decoration of the year label.

### yearStyle

Overrides the default text style used to paint each of the year entries in the year selector of the date picker.

The [TextStyle.color] of the [yearStyle] is not used, [yearForegroundColor] is used instead.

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

Creates a copy of this object with the given fields replaced with the new values.
