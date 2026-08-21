---
title: showDateRangePicker
slug: showDateRangePicker-function
---

```dart
Future<DateTimeRange?> showDateRangePicker({
  required BuildContext context,
  DateTimeRange? initialDateRange,
  required DateTime firstDate,
  required DateTime lastDate,
  DateTime? currentDate,
  DatePickerEntryMode initialEntryMode = DatePickerEntryMode.calendar,
  String? helpText,
  String? cancelText,
  String? confirmText,
  String? saveText,
  String? errorFormatText,
  String? errorInvalidText,
  String? errorInvalidRangeText,
  String? fieldStartHintText,
  String? fieldEndHintText,
  String? fieldStartLabelText,
  String? fieldEndLabelText,
  Locale? locale,
  bool barrierDismissible = true,
  Color? barrierColor,
  String? barrierLabel,
  bool useRootNavigator = true,
  RouteSettings? routeSettings,
  TextDirection? textDirection,
  TransitionBuilder? builder,
  Offset? anchorPoint,
  TextInputType keyboardType = TextInputType.datetime,
  Icon? switchToInputEntryModeIcon,
  Icon? switchToCalendarEntryModeIcon,
  SelectableDayForRangePredicate? selectableDayPredicate,
  CalendarDelegate<DateTime> calendarDelegate =
      const GregorianCalendarDelegate(),
})
```

显示一个包含 Material Design 日期范围选择器的全屏模态对话框。

当用户保存所选内容时,返回的 [Future] 会解析为用户选中的 [DateTimeRange]。如果用户取消对话框,则返回 null。

如果 [initialDateRange] 非 null,则会将其作为初始选中的日期范围。如果提供该值,`initialDateRange.start` 必须早于或等于 `initialDateRange.end`。

[firstDate] 是可选择的最早日期,[lastDate] 是可选择的最晚日期。

如果提供了初始日期范围,`initialDateRange.start` 和 `initialDateRange.end` 都必须落在 [firstDate] 和 [lastDate] 之间(含边界)。对于所有这些 [DateTime] 值,只考虑其日期部分,时间字段会被忽略。

[currentDate] 表示当前日期(即今天)。该日期会在日期网格中高亮显示。如果为 null,则使用 `DateTime.now()` 的日期。

可选参数 [initialEntryMode] 可用于以 [DatePickerEntryMode.calendar](可滚动的日历月份网格)或 [DatePickerEntryMode.input](两个文本输入字段)模式显示日期选择器。默认值为 [DatePickerEntryMode.calendar]。

{@macro material_ui.date_picker.switchToInputEntryModeIcon}

{@macro material_ui.date_picker.switchToCalendarEntryModeIcon}

{@macro material_ui.calendar_date_picker.calendarDelegate}

以下可选的字符串参数可用于覆盖对话框各部分使用的默认文本:

- [helpText],显示在对话框顶部的标签。
- [cancelText],文本输入模式下取消按钮上的标签。
- [confirmText],文本输入模式下确定按钮上的标签。
- [saveText],全屏日历模式下保存按钮上的标签。
- [errorFormatText],当输入文本不是正确的日期格式时使用的提示信息。
- [errorInvalidText],当输入文本不是可选日期时使用的提示信息。
- [errorInvalidRangeText],当日期范围无效时(例如起始日期晚于结束日期)使用的提示信息。
- [fieldStartHintText],当起始日期字段中未输入任何文本时,用于提示用户的文本。
- [fieldEndHintText],当结束日期字段中未输入任何文本时,用于提示用户的文本。
- [fieldStartLabelText],起始日期文本输入字段的标签。
- [fieldEndLabelText],结束日期文本输入字段的标签。

可选参数 [locale] 可用于设置日期选择器的语言环境。默认值为 [Localizations] 提供的环境语言环境。

可选参数 [textDirection] 可用于设置日期选择器的文本方向([TextDirection.ltr] 或 [TextDirection.rtl])。默认值为 [Directionality] 提供的环境文本方向。如果 [locale] 和 [textDirection] 都非 null,[textDirection] 会覆盖根据 [locale] 选定的方向。

[context]、[barrierDismissible]、[barrierColor]、[barrierLabel]、[useRootNavigator] 和 [routeSettings] 参数会被传给 [showDialog],其用法详见该文档说明。

[builder] 参数可用于包裹对话框组件,以添加诸如 [Theme] 这样的继承组件。

{@macro flutter.widgets.RawDialogRoute}

### 状态恢复

使用此方法不会为日期范围选择器启用状态恢复。要为日期范围选择器启用状态恢复,请将 [DateRangePickerDialog] 与 [Navigator.restorablePush] 或 [Navigator.restorablePushNamed] 配合使用。

有关状态恢复的更多信息,请参见 [RestorationManager]。

{@macro flutter.widgets.RestorationManager}

<callout-box>

此示例演示了如何创建一个可恢复的 Material 日期范围选择器。具体做法是通过指定 [MaterialApp.restorationScopeId] 启用状态恢复,并在点击按钮时使用 [Navigator.restorablePush] 推入 [DateRangePickerDialog]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/date_picker/show_date_range_picker.0.dart#body}

</callout-box>

另请参阅:

- [showDatePicker],显示一个用于选择单个日期的 Material Design 日期选择器。
- [DateTimeRange],用于描述一个日期范围。
- [DisplayFeatureSubScreen],详细说明 [DisplayFeature] 如何将屏幕划分为多个子屏幕。
