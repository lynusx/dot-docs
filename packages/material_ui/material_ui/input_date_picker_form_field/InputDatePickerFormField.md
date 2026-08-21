---
title: InputDatePickerFormField
slug: InputDatePickerFormField-class
---

一个配置为接受并校验用户输入日期的 [TextFormField]。

当此字段被保存或提交时，文本会根据环境语言区域的紧凑日期格式解析为 [DateTime]。如果输入文本无法解析为日期，将在字段下方显示 [errorFormatText] 消息。

[firstDate]、[lastDate] 和 [selectableDayPredicate] 用于约束哪些日期有效。如果输入的日期不在日期范围内，或未通过给定的判定函数，将在字段下方显示 [errorInvalidText] 消息。

另请参阅：

- [showDatePicker]，显示一个包含 Material Design 日期选择器的对话框，支持以文本方式输入日期。
- [MaterialLocalizations.parseCompactDate]，用于将文本输入解析为 [DateTime]。

## 构造函数

### new

```dart
InputDatePickerFormField({
  super.key,
  DateTime? initialDate,
  required DateTime firstDate,
  required DateTime lastDate,
  ValueChanged<DateTime>? onDateSubmitted,
  ValueChanged<DateTime>? onDateSaved,
  SelectableDayPredicate? selectableDayPredicate,
  String? errorFormatText,
  String? errorInvalidText,
  String? fieldHintText,
  String? fieldLabelText,
  TextInputType? keyboardType,
  bool autofocus = false,
  bool acceptEmptyDate = false,
  FocusNode? focusNode,
  CalendarDelegate<DateTime> calendarDelegate =
      const GregorianCalendarDelegate(),
})
```

创建一个配置为接受并校验日期的 [TextFormField]。

如果提供了可选的 [initialDate]，它将用于填充文本字段。如果提供了 [fieldHintText]，将显示该提示文本。

如果提供了 [initialDate]，它不能早于 [firstDate]，也不能晚于 [lastDate]。如果提供了 [selectableDayPredicate]，它对 [initialDate] 必须返回 `true`。

[firstDate] 必须早于或等于 [lastDate]。

## 实例属性

### acceptEmptyDate

决定日期为空时是否显示 [errorFormatText]。

默认值为 false。

如果为 true，当日期输入字段为空时不会显示 [errorFormatText]。

### autofocus

{@macro flutter.widgets.editableText.autofocus}

### calendarDelegate

{@macro material_ui.calendar_date_picker.calendarDelegate}

### errorFormatText

如果输入的日期格式不正确，显示的错误文本。

### errorInvalidText

如果日期无效，显示的错误文本。

如果日期早于 [firstDate]、晚于 [lastDate]，或未通过 [selectableDayPredicate]，则该日期无效。

### fieldHintText

[TextField] 中显示的提示文本。

如果此值为 null，默认使用日期格式字符串。例如，en_US 区域默认为“mm/dd/yyyy”。

### fieldLabelText

[TextField] 中显示的标签文本。

如果此值为 null，默认使用表示日期格式字符串的文字。例如，en_US 区域默认为“Month, Day, Year”。

### firstDate

用户可输入的最早允许 [DateTime]。

### focusNode

{@macro flutter.widgets.Focus.focusNode}

### initialDate

如果提供，将用作该字段的默认值。

### keyboardType

[TextField] 的键盘类型。

如果此值为 null，默认使用 [TextInputType.datetime]。

### lastDate

用户可输入的最晚允许 [DateTime]。

### onDateSaved

一个可选方法，在表单通过 [FormState.save] 保存时以最终日期调用。仅当输入表示一个有效的 [DateTime] 时才会被调用。

### onDateSubmitted

一个可选方法，在用户表示已完成字段文本编辑时调用。仅当输入表示一个有效的 [DateTime] 时才会被调用。

### selectableDayPredicate

用于完全控制哪些 [DateTime] 可被选中的函数。
