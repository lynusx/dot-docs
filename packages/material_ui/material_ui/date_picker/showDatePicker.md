---
title: showDatePicker
slug: showDatePicker-function
---

```dart
Future<DateTime?> showDatePicker({
  required BuildContext context,
  DateTime? initialDate,
  required DateTime firstDate,
  required DateTime lastDate,
  DateTime? currentDate,
  DatePickerEntryMode initialEntryMode = DatePickerEntryMode.calendar,
  SelectableDayPredicate? selectableDayPredicate,
  String? helpText,
  String? cancelText,
  String? confirmText,
  Locale? locale,
  bool barrierDismissible = true,
  Color? barrierColor,
  String? barrierLabel,
  bool useRootNavigator = true,
  RouteSettings? routeSettings,
  TextDirection? textDirection,
  TransitionBuilder? builder,
  DatePickerMode initialDatePickerMode = DatePickerMode.day,
  String? errorFormatText,
  String? errorInvalidText,
  String? fieldHintText,
  String? fieldLabelText,
  TextInputType? keyboardType,
  Offset? anchorPoint,
  ValueChanged<DatePickerEntryMode>? onDatePickerModeChange,
  Icon? switchToInputEntryModeIcon,
  Icon? switchToCalendarEntryModeIcon,
  CalendarDelegate<DateTime> calendarDelegate =
      const GregorianCalendarDelegate(),
})
```

显示一个包含 Material Design 日期选择器的对话框。

当用户确认对话框时,返回的 [Future] 会解析为用户选中的日期。如果用户取消对话框,则返回 null。

日期选择器首次显示时,如果 [initialDate] 非 null,将显示 [initialDate] 所在的月份,并选中 [initialDate]。否则将显示 [currentDate] 所在的月份。

[firstDate] 是可选择的最早日期,[lastDate] 是可选择的最晚日期。如果 [initialDate] 非 null,它必须落在这两个日期之间,或与其中之一相等。对于以上这些 [DateTime] 参数,只考虑其日期部分,时间字段会被忽略。它们都必须非 null。

[currentDate] 表示当前日期(即今天)。该日期会在日期网格中高亮显示。如果为 null,则使用 [DateTime.now] 的日期。

可选参数 [initialEntryMode] 可用于以 [DatePickerEntryMode.calendar](日历月份网格)或 [DatePickerEntryMode.input](文本输入字段)模式显示日期选择器。默认值为 [DatePickerEntryMode.calendar]。

{@template material_ui.date_picker.switchToInputEntryModeIcon}
可选参数 [switchToInputEntryModeIcon] 可用于在 [DatePickerEntryMode] 为 [DatePickerEntryMode.calendar] 时,在对话框角落显示一个自定义图标。点击该图标会将 [DatePickerEntryMode] 切换为 [DatePickerEntryMode.input]。如果为 null,则使用 `Icon(useMaterial3 ? Icons.edit_outlined : Icons.edit)`。
{@endtemplate}

{@template material_ui.date_picker.switchToCalendarEntryModeIcon}
可选参数 [switchToCalendarEntryModeIcon] 可用于在 [DatePickerEntryMode] 为 [DatePickerEntryMode.input] 时,在对话框角落显示一个自定义图标。点击该图标会将 [DatePickerEntryMode] 切换为 [DatePickerEntryMode.calendar]。如果为 null,则使用 `Icon(Icons.calendar_today)`。
{@endtemplate}

可选参数 [selectableDayPredicate] 函数可用于仅允许选择特定的日期。如果提供该函数,只有 [selectableDayPredicate] 返回 true 的日期才可选。例如,可用它实现仅允许选择工作日。如果提供该函数,它必须对 [initialDate] 返回 true。

{@macro material_ui.calendar_date_picker.calendarDelegate}

以下可选的字符串参数可用于覆盖对话框各部分使用的默认文本:

- [helpText],显示在对话框顶部的标签。
- [cancelText],取消按钮上的标签。
- [confirmText],确定按钮上的标签。
- [errorFormatText],当输入文本不是正确的日期格式时使用的提示信息。
- [errorInvalidText],当输入文本不是可选日期时使用的提示信息。
- [fieldHintText],当字段中未输入任何文本时,用于提示用户的文本。
- [fieldLabelText],日期文本输入字段的标签。

可选参数 [locale] 可用于设置日期选择器的语言环境。默认值为 [Localizations] 提供的环境语言环境。

可选参数 [textDirection] 可用于设置日期选择器的文本方向([TextDirection.ltr] 或 [TextDirection.rtl])。默认值为 [Directionality] 提供的环境文本方向。如果 [locale] 和 [textDirection] 都非 null,[textDirection] 会覆盖根据 [locale] 选定的方向。

[context]、[barrierDismissible]、[barrierColor]、[barrierLabel]、[useRootNavigator] 和 [routeSettings] 参数会被传给 [showDialog],其用法详见该文档说明。

[builder] 参数可用于包裹对话框组件,以添加诸如 [Theme] 这样的继承组件。

可选参数 [initialDatePickerMode] 可用于让日历日期选择器初始以 [DatePickerMode.year] 或 [DatePickerMode.day] 模式显示。默认值为 [DatePickerMode.day]。

{@macro flutter.widgets.RawDialogRoute}

<callout-box>

此示例演示了如何创建一个基本的日期选择器。点击按钮会显示一个日期选择器,并返回选中的日期。

{@macro material_ui.dartpad_guide}

{@example /example/lib/date_picker/show_date_picker.1.dart#body}

</callout-box>

### 状态恢复

使用此方法不会为日期选择器启用状态恢复。要为日期选择器启用状态恢复,请将 [DatePickerDialog] 与 [Navigator.restorablePush] 或 [Navigator.restorablePushNamed] 配合使用。

有关状态恢复的更多信息,请参见 [RestorationManager]。

{@macro flutter.widgets.RestorationManager}

<callout-box>

此示例演示了如何创建一个可恢复的 Material 日期选择器。具体做法是通过指定 [MaterialApp.restorationScopeId] 启用状态恢复,并在点击按钮时使用 [Navigator.restorablePush] 推入 [DatePickerDialog]。

{@macro material_ui.dartpad_guide}

{@example /example/lib/date_picker/show_date_picker.0.dart#body}

</callout-box>

另请参阅:

- [showDateRangePicker],显示一个用于选择日期范围的 Material Design 日期范围选择器。
- [CalendarDatePicker],提供日期选择器对话框所使用的日历网格。
- [InputDatePickerFormField],提供用于输入日期的文本输入字段。
- [DisplayFeatureSubScreen],详细说明 [DisplayFeature] 如何将屏幕划分为多个子屏幕。
- [showTimePicker],显示一个包含 Material Design 时间选择器的对话框。
