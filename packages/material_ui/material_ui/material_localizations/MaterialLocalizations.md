---
title: MaterialLocalizations
slug: MaterialLocalizations-class
---

定义 Material 组件所使用的本地化资源值。

另请参阅：

- [DefaultMaterialLocalizations]，此接口的默认实现（仅支持英语）。
- [GlobalMaterialLocalizations]，为多种语言提供 Material 本地化支持。

## 静态方法

### of

```dart
MaterialLocalizations of(BuildContext context)
```

从包含给定上下文的最近 [Localizations] 实例中获取 `MaterialLocalizations`。

如果在给定的 `context` 中没有可用的 [MaterialLocalizations]，此方法会抛出异常。

此方法只是以下代码的便捷简写：`Localizations.of<MaterialLocalizations>(context, MaterialLocalizations)!`。

对此类所定义的本地化资源的引用，通常都是通过这个方法来编写的。例如：

```dart
tooltip: MaterialLocalizations.of(context).backButtonTooltip,
```

## 实例属性

### alertDialogLabel

no setter
警告对话框组件打开时，无障碍工具（TalkBack 或 VoiceOver）朗读的标签。

### anteMeridiemAbbreviation

no setter
时间选择器中显示的"上午"缩写。

### backButtonTooltip

no setter
[BackButton] 的工具提示。

### bottomSheetLabel

no setter
[BottomSheet] 的标签，用作 [scrimOnTapHint] 的 `modalRouteContentName`。

### calendarModeButtonLabel

no setter
日期选择器日历模式按钮所使用的工具提示。

### cancelButtonLabel

no setter
"取消"按钮和菜单项的标签。

### clearButtonTooltip

no setter
[SearchAnchor] 搜索视图中，用于清空文本的清除按钮的工具提示。

### closeButtonLabel

no setter
"关闭"按钮和菜单项的标签。

### closeButtonTooltip

no setter
[CloseButton] 的工具提示。

### collapsedHint

no setter
描述 [ExpansionTile] 折叠状态的语义提示。

### collapsedIconTapHint

no setter
描述在已折叠的 [ExpandIcon] 上进行点击操作的语义提示。

### continueButtonLabel

no setter
"继续"按钮和菜单项的标签。

### copyButtonLabel

no setter
"复制"编辑按钮和菜单项的标签。

### currentDateLabel

no setter
表示给定日期为当前日期的标签。

### cutButtonLabel

no setter
"剪切"编辑按钮和菜单项的标签。

### dateHelpText

no setter
在空的 [InputDatePickerFormField] 上使用的帮助文本，用于向用户提示所要求的日期格式。

### dateInputLabel

no setter
用于描述 [InputDatePickerFormField] 中所使用文本框的标签。

### dateOutOfRangeLabel

no setter
当用户输入的日期超出日期选择器（[showDateRangePicker]）的有效范围时，向用户显示的错误消息。

### datePickerHelpText

no setter
使用 [showDatePicker] 创建的日期选择器对话框标题栏中使用的标签。

### dateRangeEndLabel

no setter
使用 [showDateRangePicker] 创建的日期范围选择器中，用于结束日期输入框的标签。

### dateRangePickerHelpText

no setter
使用 [showDateRangePicker] 创建的日期范围选择器对话框标题栏中使用的标签。

### dateRangeStartLabel

no setter
使用 [showDateRangePicker] 创建的日期范围选择器中，用于起始日期输入框的标签。

### dateSeparator

no setter
用于分隔紧凑日期格式各部分的字符串（例如 mm/dd/yyyy 的分隔符为 "/"）。

### deleteButtonTooltip

no setter
[Chip] 上删除按钮的工具提示。

### dialModeButtonLabel

no setter
用于将时间选择器切换到 [TimePickerEntryMode.dial] 模式的工具提示。

### dialogLabel

no setter
对话框组件打开时，无障碍工具（TalkBack 或 VoiceOver）朗读的标签。

### drawerLabel

no setter
抽屉组件打开时，无障碍工具（TalkBack 或 VoiceOver）朗读的标签。

### expandedHint

no setter
描述 [ExpansionTile] 展开状态的语义提示。

### expandedIconTapHint

no setter
描述在已展开的 [ExpandIcon] 上进行点击操作的语义提示。

### expansionTileCollapsedHint

no setter
在 iOS 和 macOS 上，描述在已折叠的 [ExpansionTile] 上进行点击操作的语义提示。此提示会附加在 [expandedHint] 提示之后，以提供该操作更详细的描述，例如"已折叠，双击以展开"。

### expansionTileCollapsedTapHint

no setter
描述在已折叠的 [ExpansionTile] 上进行点击操作的语义提示。

### expansionTileExpandedHint

no setter
在 iOS 和 macOS 上，描述在已展开的 [ExpansionTile] 上进行点击操作的语义提示。此提示会附加在 [collapsedHint] 提示之后，以提供该操作更详细的描述，例如"已展开，双击以折叠"。

### expansionTileExpandedTapHint

no setter
描述在已展开的 [ExpansionTile] 上进行点击操作的语义提示。

### firstDayOfWeekIndex

no setter
一周中第一天的索引，其中 0 表示周日，6 表示周六。

此获取器（getter）与 [narrowWeekdays] 兼容。例如：

```dart
 MaterialLocalizations localizations = MaterialLocalizations.of(context);
// The name of the first day of week for the current locale.
String firstDayOfWeek = localizations.narrowWeekdays[localizations.firstDayOfWeekIndex];
```

### firstPageTooltip

no setter
[PaginatedDataTable] 的"第一页"按钮的工具提示。

### hideAccountsLabel

no setter
[UserAccountsDrawerHeader] 上用于隐藏账户列表的按钮所使用的语义标签。

### inputDateModeButtonLabel

no setter
日期选择器文本输入模式按钮所使用的工具提示。

### inputTimeModeButtonLabel

no setter
用于将时间选择器切换到 [TimePickerEntryMode.input] 模式的工具提示。

### invalidDateFormatLabel

no setter
当用户在 [InputDatePickerFormField] 中输入的文本字符串不是有效日期格式时，向用户显示的错误消息。

### invalidDateRangeLabel

no setter
当用户在使用 [showDateRangePicker] 创建的日期范围选择器的输入模式中输入了无效日期范围时，向用户显示的错误消息。

### invalidTimeLabel

no setter
使用 [showTimePicker] 创建的时间选择器对话框在 [TimePickerEntryMode.input] 模式下的错误消息。

### keyboardKeyAlt

no setter
键盘按键 [LogicalKeyboardKey.alt] 的快捷标签。

### keyboardKeyAltGraph

no setter
键盘按键 [LogicalKeyboardKey.altGraph] 的快捷标签。

### keyboardKeyBackspace

no setter
键盘按键 [LogicalKeyboardKey.backspace] 的快捷标签。

### keyboardKeyCapsLock

no setter
键盘按键 [LogicalKeyboardKey.capsLock] 的快捷标签。

### keyboardKeyChannelDown

no setter
键盘按键 [LogicalKeyboardKey.channelDown] 的快捷标签。

### keyboardKeyChannelUp

no setter
键盘按键 [LogicalKeyboardKey.channelUp] 的快捷标签。

### keyboardKeyControl

no setter
键盘按键 [LogicalKeyboardKey.control] 的快捷标签。

### keyboardKeyDelete

no setter
键盘按键 [LogicalKeyboardKey.delete] 的快捷标签。

### keyboardKeyEject

no setter
键盘按键 [LogicalKeyboardKey.eject] 的快捷标签。

### keyboardKeyEnd

no setter
键盘按键 [LogicalKeyboardKey.end] 的快捷标签。

### keyboardKeyEscape

no setter
键盘按键 [LogicalKeyboardKey.escape] 的快捷标签。

### keyboardKeyFn

no setter
键盘按键 [LogicalKeyboardKey.fn] 的快捷标签。

### keyboardKeyHome

no setter
键盘按键 [LogicalKeyboardKey.home] 的快捷标签。

### keyboardKeyInsert

no setter
键盘按键 [LogicalKeyboardKey.insert] 的快捷标签。

### keyboardKeyMeta

no setter
键盘按键 [LogicalKeyboardKey.meta] 的快捷标签。

### keyboardKeyMetaMacOs

no setter
macOS 上键盘按键 [LogicalKeyboardKey.meta] 的快捷标签。

### keyboardKeyMetaWindows

no setter
Windows 上键盘按键 [LogicalKeyboardKey.meta] 的快捷标签。

### keyboardKeyNumLock

no setter
键盘按键 [LogicalKeyboardKey.numLock] 的快捷标签。

### keyboardKeyNumpad0

no setter
键盘按键 [LogicalKeyboardKey.numpad0] 的快捷标签。

### keyboardKeyNumpad1

no setter
键盘按键 [LogicalKeyboardKey.numpad1] 的快捷标签。

### keyboardKeyNumpad2

no setter
键盘按键 [LogicalKeyboardKey.numpad2] 的快捷标签。

### keyboardKeyNumpad3

no setter
键盘按键 [LogicalKeyboardKey.numpad3] 的快捷标签。

### keyboardKeyNumpad4

no setter
键盘按键 [LogicalKeyboardKey.numpad4] 的快捷标签。

### keyboardKeyNumpad5

no setter
键盘按键 [LogicalKeyboardKey.numpad5] 的快捷标签。

### keyboardKeyNumpad6

no setter
键盘按键 [LogicalKeyboardKey.numpad6] 的快捷标签。

### keyboardKeyNumpad7

no setter
键盘按键 [LogicalKeyboardKey.numpad7] 的快捷标签。

### keyboardKeyNumpad8

no setter
键盘按键 [LogicalKeyboardKey.numpad8] 的快捷标签。

### keyboardKeyNumpad9

no setter
键盘按键 [LogicalKeyboardKey.numpad9] 的快捷标签。

### keyboardKeyNumpadAdd

no setter
键盘按键 [LogicalKeyboardKey.numpadAdd] 的快捷标签。

### keyboardKeyNumpadComma

no setter
键盘按键 [LogicalKeyboardKey.numpadComma] 的快捷标签。

### keyboardKeyNumpadDecimal

no setter
键盘按键 [LogicalKeyboardKey.numpadDecimal] 的快捷标签。

### keyboardKeyNumpadDivide

no setter
键盘按键 [LogicalKeyboardKey.numpadDivide] 的快捷标签。

### keyboardKeyNumpadEnter

no setter
键盘按键 [LogicalKeyboardKey.numpadEnter] 的快捷标签。

### keyboardKeyNumpadEqual

no setter
键盘按键 [LogicalKeyboardKey.numpadEqual] 的快捷标签。

### keyboardKeyNumpadMultiply

no setter
键盘按键 [LogicalKeyboardKey.numpadMultiply] 的快捷标签。

### keyboardKeyNumpadParenLeft

no setter
键盘按键 [LogicalKeyboardKey.numpadParenLeft] 的快捷标签。

### keyboardKeyNumpadParenRight

no setter
键盘按键 [LogicalKeyboardKey.numpadParenRight] 的快捷标签。

### keyboardKeyNumpadSubtract

no setter
键盘按键 [LogicalKeyboardKey.numpadSubtract] 的快捷标签。

### keyboardKeyPageDown

no setter
键盘按键 [LogicalKeyboardKey.pageDown] 的快捷标签。

### keyboardKeyPageUp

no setter
键盘按键 [LogicalKeyboardKey.pageUp] 的快捷标签。

### keyboardKeyPower

no setter
键盘按键 [LogicalKeyboardKey.power] 的快捷标签。

### keyboardKeyPowerOff

no setter
键盘按键 [LogicalKeyboardKey.powerOff] 的快捷标签。

### keyboardKeyPrintScreen

no setter
键盘按键 [LogicalKeyboardKey.printScreen] 的快捷标签。

### keyboardKeyScrollLock

no setter
键盘按键 [LogicalKeyboardKey.scrollLock] 的快捷标签。

### keyboardKeySelect

no setter
键盘按键 [LogicalKeyboardKey.select] 的快捷标签。

### keyboardKeyShift

no setter
键盘按键 [LogicalKeyboardKey.shift] 的快捷标签。

### keyboardKeySpace

no setter
键盘按键 [LogicalKeyboardKey.space] 的快捷标签。

### lastPageTooltip

no setter
[PaginatedDataTable] 的"最后一页"按钮的工具提示。

### licensesPageTitle

no setter
[LicensePage] 组件的标题。

### lookUpButtonLabel

no setter
"查询"编辑按钮和菜单项的标签。

### menuBarMenuLabel

no setter
MenuBarMenu 组件打开时，无障碍工具（TalkBack 或 VoiceOver）朗读的标签。

### menuDismissLabel

no setter
上下文菜单所使用的语义标签，无障碍工具（TalkBack 或 VoiceOver）会朗读它，表示点击操作会关闭该上下文菜单。

### modalBarrierDismissLabel

no setter
模态屏障所使用的语义标签，无障碍工具（TalkBack 或 VoiceOver）会朗读它，表示点击操作会关闭该屏障。

举例来说，模态屏障可能出现在警告框或弹出框的后面，用于阻止用户与其后方元素进行交互。

### moreButtonTooltip

no setter
文本选择菜单溢出时"更多"按钮的工具提示。

### narrowWeekdays

no setter
窄格式的星期名称列表，通常是完整名称的 1 或 2 个字母缩写。

此列表以对应周日的值开头，以周六结尾。使用 [firstDayOfWeekIndex] 可以在此列表中查找一周的第一天。

示例：

- 美式英语：S, M, T, W, T, F, S
- 俄语：вс, пн, вт, ср, чт, пт, сб——注意，即使俄语中一周的第一天是周一，此列表仍以 вс（周日）开头。

### nextMonthTooltip

no setter
[CalendarDatePicker] 的"下个月"按钮的工具提示。

### nextPageTooltip

no setter
[PaginatedDataTable] 的"下一页"按钮的工具提示。

### okButtonLabel

no setter
"确定"按钮和菜单项的标签。

### openAppDrawerTooltip

no setter
前置 [AppBar] 菜单（俗称"汉堡"）按钮的工具提示。

### pasteButtonLabel

no setter
"粘贴"编辑按钮和菜单项的标签。

### popupMenuLabel

no setter
弹出菜单组件打开时，无障碍工具（TalkBack 或 VoiceOver）朗读的标签。

### postMeridiemAbbreviation

no setter
时间选择器中显示的"下午"缩写。

### previousMonthTooltip

no setter
[CalendarDatePicker] 的"上个月"按钮的工具提示。

### previousPageTooltip

no setter
[PaginatedDataTable] 的"上一页"按钮的工具提示。

### refreshIndicatorSemanticLabel

no setter
[RefreshIndicator] 的默认语义标签。

### reorderItemDown

no setter
[ReorderableListView] 用于将列表中的项在列表中向下移动一位的语义标签。

### reorderItemLeft

no setter
[ReorderableListView] 用于将列表中的项在列表中向左移动一位的语义标签。

### reorderItemRight

no setter
[ReorderableListView] 用于将列表中的项在列表中向右移动一位的语义标签。

### reorderItemToEnd

no setter
[ReorderableListView] 用于将列表中的项移动到列表末尾的语义标签。

### reorderItemToStart

no setter
[ReorderableListView] 用于将列表中的项移动到列表开头的语义标签。

### reorderItemUp

no setter
[ReorderableListView] 用于将列表中的项在列表中向上移动一位的语义标签。

### rowsPerPageTitle

no setter
[PaginatedDataTable] 的"每页行数"页脚的标题。

### saveButtonLabel

no setter
"保存"按钮的标签。目前用于日期范围选择器的全屏模式。

### scanTextButtonLabel

no setter
"扫描文本"（OCR）编辑按钮和菜单项的标签。

### scrimLabel

no setter
渲染在 [BottomSheet] 下方遮罩层的标签。

### scriptCategory

no setter
为 [ThemeData.textTheme] 定义本地化的 [TextStyle] 几何属性。

[scriptCategory] 依据 https://material.io/go/design-typography 中定义的三种语言类别，为 [Typography.geometryThemeFor] 方法定义 [TextTheme] 的整体几何属性。

一般来说，对于比标题样式小的文本样式，`ScriptCategory.tall` 和 `ScriptCategory.dense` 脚本的字号比 `ScriptCategory.englishLike` 脚本的字号大一个单位。

### searchFieldLabel

no setter
表示某个文本框是搜索框的标签。此标签会用作该文本框中的提示文本。

### searchWebButtonLabel

no setter
"网页搜索"编辑按钮和菜单项的标签。

### selectAllButtonLabel

no setter
"全选"编辑按钮和菜单项的标签。

### selectYearSemanticsLabel

no setter
当用户进入使用 [showDatePicker] 创建的日期选择器对话框中 [CalendarDatePicker] 的年份选择模式时，用于播报的语义标签。

### selectedDateLabel

no setter
用于描述通过 [showDatePicker] 调起的日历选择器中所选日期的语义标签。

### shareButtonLabel

no setter
"分享"编辑按钮和菜单项的标签。

### showAccountsLabel

no setter
[UserAccountsDrawerHeader] 上用于显示账户列表的按钮所使用的语义标签。

### showMenuTooltip

no setter
[PopupMenuButton] 的默认工具提示。

### signedInLabel

no setter
用于表示 [UserAccountsDrawerHeader] 组件中当前已登录账户的语义标签。

### timePickerDialHelpText

no setter
使用 [showTimePicker] 创建的时间选择器对话框在 [TimePickerEntryMode.dial] 模式下，标题栏中使用的标签。

### timePickerHourLabel

no setter
使用 [showTimePicker] 创建的时间选择器对话框在 [TimePickerEntryMode.input] 模式下，小时输入框下方使用的标签。

### timePickerHourModeAnnouncement

no setter
当使用 [showTimePicker] 调起的时间选择器被设置为小时选择模式时，进行的文本转语音播报。

### timePickerInputHelpText

no setter
使用 [showTimePicker] 创建的时间选择器对话框在 [TimePickerEntryMode.input] 模式下，标题栏中使用的标签。

### timePickerMinuteLabel

no setter
使用 [showTimePicker] 创建的时间选择器对话框在 [TimePickerEntryMode.input] 模式下，分钟输入框下方使用的标签。

### timePickerMinuteModeAnnouncement

no setter
当使用 [showTimePicker] 调起的时间选择器被设置为分钟选择模式时，进行的文本转语音播报。

### unspecifiedDate

no setter
在日期选择器中，用于表示尚未输入或选择日期的标签。

### unspecifiedDateRange

no setter
在日期范围选择器中，用于表示尚未输入或选择日期范围的标签。

### viewLicensesButtonLabel

no setter
[AboutDialog] 中用于显示 [LicensePage] 的按钮的标签。

## 实例方法

### aboutListTileTitle

```dart
String aboutListTileTitle(String applicationName)
```

[AboutListTile] 的默认标题。

### dateRangeEndDateSemanticLabel

```dart
String dateRangeEndDateSemanticLabel(String formattedDate)
```

用于日期范围选择器日期网格中所选结束日期的语义标签。

### dateRangeStartDateSemanticLabel

```dart
String dateRangeStartDateSemanticLabel(String formattedDate)
```

用于日期范围选择器日期网格中所选起始日期的语义标签。

### formatCompactDate

```dart
String formatCompactDate(DateTime date)
```

以紧凑格式格式化日期。

通常只使用日、月、年的数字值。

示例：

- 美式英语：02/21/2019
- 俄语：21.02.2019

另请参阅：

- [parseCompactDate]，可将紧凑日期字符串转换为 [DateTime]。

### formatDecimal

```dart
String formatDecimal(int number)
```

将 [number] 格式化为十进制数，并根据需要插入符合当前语言环境习惯的千位分隔符。

### formatFullDate

```dart
String formatFullDate(DateTime date)
```

以长格式格式化星期几、月份、月中的日期以及年份。

不会缩写名称。当无障碍模式开启时，会出现在使用 [showDatePicker] 调起的日期选择器的语音播报中。

示例：

- 美式英语：Wednesday, September 27, 2017
- 俄语：Среда, Сентябрь 27, 2017

### formatHour

```dart
String formatHour(
  TimeOfDay timeOfDay, {
  bool alwaysUse24HourFormat = false,
})
```

根据 [timeOfDayFormat] 的值，格式化给定时间中的 [TimeOfDay.hour]。

如果 [alwaysUse24HourFormat] 为 true，则使用 [HourFormat.HH] 格式化小时，而不是使用当前语言环境的默认格式。

### formatMediumDate

```dart
String formatMediumDate(DateTime date)
```

使用中等宽度格式格式化日期。

会缩写月份和星期几。此格式出现在使用 [showDatePicker] 调起的日期选择器的标题栏中。

示例：

- 美式英语：Wed, Sep 27
- 俄语：ср, сент. 27

### formatMinute

```dart
String formatMinute(TimeOfDay timeOfDay)
```

根据 [timeOfDayFormat] 的值，格式化给定时间中的 [TimeOfDay.minute]。

### formatMonthYear

```dart
String formatMonthYear(DateTime date)
```

格式化给定 [date] 的月份和年份。

返回的字符串不包含月中的日期。此格式出现在使用 [showDatePicker] 调起的日期选择器中。

### formatShortDate

```dart
String formatShortDate(DateTime date)
```

使用短格式格式化日期。

包含月份的缩写、日期和年份。

示例：

- 美式英语：Feb 21, 2019
- 俄语：21 февр. 2019 г.

### formatShortMonthDay

```dart
String formatShortMonthDay(DateTime date)
```

格式化给定 [date] 的月份和日期。

示例：

- 美式英语：Feb 21
- 俄语：21 февр.

### formatTimeOfDay

```dart
String formatTimeOfDay(
  TimeOfDay timeOfDay, {
  bool alwaysUse24HourFormat = false,
})
```

根据 [timeOfDayFormat] 的值格式化 [timeOfDay]。

如果 [alwaysUse24HourFormat] 为 true，则使用 [HourFormat.HH] 格式化小时，而不是使用当前语言环境的默认格式。此值通常从 [MediaQueryData.alwaysUse24HourFormat] 传入，其行为因平台而异。

### formatYear

```dart
String formatYear(DateTime date)
```

完整的不缩写年份格式，例如 2017 而非 17。

### licensesPackageDetailText

```dart
String licensesPackageDetailText(int licenseCount)
```

[LicensePage] 组件中某个软件包的副标题。

### pageRowsInfoTitle

```dart
String pageRowsInfoTitle(
  int firstRow,
  int lastRow,
  int rowCount,
  bool rowCountIsApproximate,
)
```

[PaginatedDataTable] 行信息页脚的标题。

### parseCompactDate

```dart
DateTime? parseCompactDate(String? inputString)
```

将给定的紧凑日期格式字符串转换为 [DateTime]。

该字符串的格式必须是给定语言环境下的有效紧凑日期格式。如果文本不表示有效日期，则返回 `null`。

另请参阅：

- [formatCompactDate]，可将 [DateTime] 转换为紧凑格式的字符串。

### remainingTextFieldCharacterCount

```dart
String remainingTextFieldCharacterCount(int remaining)
```

[TextField] 字符计数器的标签。

### scrimOnTapHint

```dart
String scrimOnTapHint(String modalRouteContentName)
```

点击模态路由内容下方遮罩层时播报的提示文本。

### selectedRowCountTitle

```dart
String selectedRowCountTitle(int selectedRowCount)
```

[PaginatedDataTable] 已选中行数标题栏的标题。

### tabLabel

```dart
String tabLabel({required int tabIndex, required int tabCount})
```

[TabBar] 中某个选项卡使用的无障碍标签。

此消息描述所选选项卡的索引以及选项卡的总数，例如在美式英语中为"Tab 1 of 2"。

`tabIndex` 和 `tabCount` 必须大于或等于 1。

### timeOfDayFormat

```dart
TimeOfDayFormat timeOfDayFormat({
  bool alwaysUse24HourFormat = false,
})
```

用于布局时间选择器的格式。

[TimeOfDayFormat] 枚举值的文档提供了每种受支持布局的详细信息。
