---
title: showTimePicker
slug: showTimePicker-function
---

```dart
Future<TimeOfDay?> showTimePicker({
  required BuildContext context,
  required TimeOfDay initialTime,
  TransitionBuilder? builder,
  bool barrierDismissible = true,
  Color? barrierColor,
  String? barrierLabel,
  bool useRootNavigator = true,
  TimePickerEntryMode initialEntryMode = TimePickerEntryMode.dial,
  String? cancelText,
  String? confirmText,
  String? helpText,
  String? errorInvalidText,
  String? hourLabelText,
  String? minuteLabelText,
  RouteSettings? routeSettings,
  EntryModeChangeCallback? onEntryModeChanged,
  Offset? anchorPoint,
  Orientation? orientation,
  Icon? switchToInputEntryModeIcon,
  Icon? switchToTimerEntryModeIcon,
  bool emptyInitialInput = false,
})
```

显示一个包含 Material Design 时间选择器的对话框。

当用户关闭对话框时，返回的 Future 会解析为用户选中的时间。如果用户取消了对话框，则返回 null。

<callout-box>

显示一个 [initialTime] 等于当前时间的对话框。

```dart
Future<TimeOfDay?> selectedTime = showTimePicker(
  initialTime: TimeOfDay.now(),
  context: context,
);
```

</callout-box>

[context]、[barrierDismissible]、[barrierColor]、[barrierLabel]、[useRootNavigator] 和 [routeSettings] 参数会被传给 [showDialog]，其文档中讨论了这些参数的用法。

[builder] 参数可用于包裹对话框组件，以添加诸如 [Localizations.override]、[Directionality] 或 [MediaQuery] 之类的继承组件。

`initialEntryMode` 参数可用于确定选择器最初的时间输入选择方式（时钟表盘或文本输入）。

可以为 [helpText]、[cancelText]、[errorInvalidText]、[hourLabelText]、[minuteLabelText] 和 [confirmText] 提供可选字符串，以覆盖默认值。

可选的 [orientation] 参数用于设置显示对话框时使用的 [Orientation]。默认情况下，方向是根据环境 [MediaQuery] 的 [MediaQueryData.size] 推导得出的：宽尺寸使用横向，高尺寸使用纵向。使用此参数可以覆盖默认设置，强制对话框以纵向或横向模式显示。

{@template material_ui.time_picker.switchToInputEntryModeIcon}
可选的 [switchToInputEntryModeIcon] 参数用于自定义当 [TimePickerEntryMode] 为 [TimePickerEntryMode.dial] 时显示的输入方式图标。

默认使用一个以 [Icons.keyboard_outlined] 为图标的 [Icon] 组件。
{@endtemplate}

{@template material_ui.time_picker.switchToTimerEntryModeIcon}
可选的 [switchToTimerEntryModeIcon] 参数用于自定义当 [TimePickerEntryMode] 为 [TimePickerEntryMode.input] 时显示的输入方式图标。

默认使用一个以 [Icons.access_time] 为图标的 [Icon] 组件。
{@endtemplate}

{@macro flutter.widgets.RawDialogRoute}

默认情况下，时间选择器的颜色取自整体主题的 [ColorScheme]。也可以通过为整体主题提供 [TimePickerThemeData] 来进一步自定义时间选择器。

<callout-box>

显示一个文字方向被覆盖为 [TextDirection.rtl] 的对话框。

```dart
Future<TimeOfDay?> selectedTimeRTL = showTimePicker(
  context: context,
  initialTime: TimeOfDay.now(),
  builder: (BuildContext context, Widget? child) {
    return Directionality(
      textDirection: TextDirection.rtl,
      child: child!,
    );
  },
);
```

</callout-box>

<callout-box>

显示一个时间始终以 24 小时制显示的对话框。

```dart
Future<TimeOfDay?> selectedTime24Hour = showTimePicker(
  context: context,
  initialTime: const TimeOfDay(hour: 10, minute: 47),
  builder: (BuildContext context, Widget? child) {
    return MediaQuery(
      data: MediaQuery.of(context).copyWith(alwaysUse24HourFormat: true),
      child: child!,
    );
  },
);
```

</callout-box>

<callout-box>

此示例展示了如何打开一个时间选择器，并探索可显示的几种不同类型时间选择器的变化。

{@macro material_ui.dartpad_guide}

{@example /example/lib/time_picker/show_time_picker.0.dart#body}

</callout-box>

另请参阅：

- [showDatePicker]，显示一个包含 Material Design 日期选择器的对话框。
- [TimePickerThemeData]，允许自定义时间选择器的颜色、排版和形状。
- [DisplayFeatureSubScreen]，记录了 [DisplayFeature] 如何将屏幕拆分为多个子屏幕的具体细节。
