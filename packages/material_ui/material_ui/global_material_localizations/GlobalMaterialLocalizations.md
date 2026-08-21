---
title: GlobalMaterialLocalizations
slug: GlobalMaterialLocalizations-class
---

使用 `intl` 包为 material 组件实现本地化字符串，用于日期和时间格式化。

## 支持的语言

此类支持具有以下 [Locale.languageCode] 的语言区域：

{@macro flutter.localizations.material.languages}

该列表可通过 [kMaterialSupportedLanguages] 以编程方式获取。

## 示例代码

要在 [MaterialApp] 中包含此类提供的本地化，需将 [GlobalMaterialLocalizations.delegates] 添加到 [MaterialApp.localizationsDelegates]，并使用 [MaterialApp.supportedLocales] 指定应用支持的语言区域：

```dart
const MaterialApp(
  localizationsDelegates: GlobalMaterialLocalizations.delegates,
  supportedLocales: <Locale>[
    Locale('en', 'US'), // 美式英语
    Locale('he', 'IL'), // 以色列希伯来语
    // ...
  ],
  // ...
)
```

## 重写翻译

要创建一个与现有语言的翻译相似、但字符串略有不同的翻译，请直接子类化相应的翻译类，然后创建一个 [LocalizationsDelegate<MaterialLocalizations>] 子类来定义如何加载它。

避免子类化不相关的语言（例如，子类化 [MaterialLocalizationEn] 后向构造函数传入一个非英语的 `localeName`）。这样做会导致特定语言区域行为的混乱，尤其是那些依据 `localeName` 决定复数形式的翻译会出现无效结果。子类化现有语言的翻译只适合对现有字符串做小幅修改。若要完全提供一种全新的语言，请直接实现 [MaterialLocalizations]。

另请参阅：

- Flutter 国际化教程，<https://flutter.dev/to/internationalization/>。
- [DefaultMaterialLocalizations]，仅提供美式英语翻译。

## 构造函数

### new

```dart
const GlobalMaterialLocalizations({
  required String _localeName,
  required intl.DateFormat _fullYearFormat,
  required intl.DateFormat _compactDateFormat,
  required intl.DateFormat _shortDateFormat,
  required intl.DateFormat _mediumDateFormat,
  required intl.DateFormat _longDateFormat,
  required intl.DateFormat _yearMonthFormat,
  required intl.DateFormat _shortMonthDayFormat,
  required intl.NumberFormat _decimalFormat,
  required intl.NumberFormat _twoDigitZeroPaddedFormat,
})
```

初始化一个对象，为给定的 `locale` 定义 material 组件的本地化字符串。

这些参数用于数据的进一步运行时本地化，特别是用于选择复数形式、日期和时间格式化，以及数字格式化。它们分别对应以下值：

1. 该语言区域通过 [Intl.canonicalizedLocale] 返回的字符串。2. 用于 [formatYear] 的 [DateFormat]。3. 用于 [formatShortDate] 的 [DateFormat]。4. 用于 [formatMediumDate] 的 [DateFormat]。5. 用于 [formatFullDate] 的 [DateFormat]。6. 用于 [formatMonthYear] 的 [DateFormat]。7. 用于 [formatShortMonthDay] 的 [DateFormat]。8. 用于 [formatDecimal] 的 [NumberFormat]（当 [timeOfDayFormat] 不使用 [HourFormat.HH] 时，也用于 [formatHour] 和 [formatTimeOfDay]）。9. 当 [timeOfDayFormat] 使用 [HourFormat.HH] 时，用于 [formatHour] 及 [formatTimeOfDay] 中小时部分的 [NumberFormat]，也用于 [formatMinute] 及 [formatTimeOfDay] 中分钟部分。

[narrowWeekdays] 和 [firstDayOfWeekIndex] 属性使用 [formatFullDate] 所用 [intl.DateFormat] 中的值。

## 静态属性

### delegate

[MaterialLocalizations] 的 [LocalizationsDelegate]。

大多数国际化应用会将 [GlobalMaterialLocalizations.delegates] 用作 [MaterialApp.localizationsDelegates] 的值，以同时包含 material 库和 widgets 库的本地化。

### delegates

供国际化应用通常使用的 [MaterialApp.localizationsDelegates] 值。

## 示例代码

要在 [MaterialApp] 中同时包含此类和 [GlobalWidgetsLocalizations] 提供的本地化，请将 [GlobalMaterialLocalizations.delegates] 用作 [MaterialApp.localizationsDelegates] 的值，并使用 [MaterialApp.supportedLocales] 指定应用支持的语言区域：

```dart
const MaterialApp(
  localizationsDelegates: GlobalMaterialLocalizations.delegates,
  supportedLocales: <Locale>[
    Locale('en', 'US'), // 英语
    Locale('he', 'IL'), // 希伯来语
  ],
  // ...
)
```

## 实例属性

### aboutListTileTitleRaw

无设置器（no setter）
[aboutListTileTitle] 的原始版本，字符串中逐字保留 `$applicationName`。

### dateRangeEndDateSemanticLabelRaw

无设置器（no setter）
[dateRangeEndDateSemanticLabel] 的原始版本，字符串中逐字保留 `$fullDate`。

### dateRangeStartDateSemanticLabelRaw

无设置器（no setter）
[dateRangeStartDateSemanticLabel] 的原始版本，字符串中逐字保留 `$formattedDate`。

### licensesPackageDetailTextFew

无设置器（no setter）
[licensesPackageDetailText] 的"few"形式。

此形式为可选。

另请参阅：

- [licensesPackageDetailTextZero]，"zero"形式
- [licensesPackageDetailTextOne]，"one"形式
- [licensesPackageDetailTextTwo]，"two"形式
- [licensesPackageDetailTextFew]，"few"形式
- [licensesPackageDetailTextMany]，"many"形式
- [licensesPackageDetailTextOther]，"other"形式

### licensesPackageDetailTextMany

无设置器（no setter）
[licensesPackageDetailText] 的"many"形式。

此形式为可选。

另请参阅：

- [licensesPackageDetailTextZero]，"zero"形式
- [licensesPackageDetailTextOne]，"one"形式
- [licensesPackageDetailTextTwo]，"two"形式
- [licensesPackageDetailTextFew]，"few"形式
- [licensesPackageDetailTextMany]，"many"形式
- [licensesPackageDetailTextOther]，"other"形式

### licensesPackageDetailTextOne

无设置器（no setter）
[licensesPackageDetailText] 的"one"形式。

此形式为可选。

另请参阅：

- [licensesPackageDetailTextZero]，"zero"形式
- [licensesPackageDetailTextOne]，"one"形式
- [licensesPackageDetailTextTwo]，"two"形式
- [licensesPackageDetailTextFew]，"few"形式
- [licensesPackageDetailTextMany]，"many"形式
- [licensesPackageDetailTextOther]，"other"形式

### licensesPackageDetailTextOther

无设置器（no setter）
[licensesPackageDetailText] 的"other"形式。

此形式为必需。

另请参阅：

- [licensesPackageDetailTextZero]，"zero"形式
- [licensesPackageDetailTextOne]，"one"形式
- [licensesPackageDetailTextTwo]，"two"形式
- [licensesPackageDetailTextFew]，"few"形式
- [licensesPackageDetailTextMany]，"many"形式
- [licensesPackageDetailTextOther]，"other"形式

### licensesPackageDetailTextTwo

无设置器（no setter）
[licensesPackageDetailText] 的"two"形式。

此形式为可选。

另请参阅：

- [licensesPackageDetailTextZero]，"zero"形式
- [licensesPackageDetailTextOne]，"one"形式
- [licensesPackageDetailTextTwo]，"two"形式
- [licensesPackageDetailTextFew]，"few"形式
- [licensesPackageDetailTextMany]，"many"形式
- [licensesPackageDetailTextOther]，"other"形式

### licensesPackageDetailTextZero

无设置器（no setter）
[licensesPackageDetailText] 的"zero"形式。

此形式为可选。

另请参阅：

- [licensesPackageDetailTextZero]，"zero"形式
- [licensesPackageDetailTextOne]，"one"形式
- [licensesPackageDetailTextTwo]，"two"形式
- [licensesPackageDetailTextFew]，"few"形式
- [licensesPackageDetailTextMany]，"many"形式
- [licensesPackageDetailTextOther]，"other"形式

### pageRowsInfoTitleApproximateRaw

无设置器（no setter）
[pageRowsInfoTitle] 的原始版本，字符串中逐字保留 `$firstRow`、`$lastRow` 和 `$rowCount`，用于值为近似值的情况。

### pageRowsInfoTitleRaw

无设置器（no setter）
[pageRowsInfoTitle] 的原始版本，字符串中逐字保留 `$firstRow`、`$lastRow` 和 `$rowCount`，用于值为精确值的情况。

### remainingTextFieldCharacterCountFew

无设置器（no setter）
[remainingTextFieldCharacterCount] 的"few"形式。

此形式为可选。

另请参阅：

- [remainingTextFieldCharacterCountZero]，"zero"形式
- [remainingTextFieldCharacterCountOne]，"one"形式
- [remainingTextFieldCharacterCountTwo]，"two"形式
- [remainingTextFieldCharacterCountFew]，"few"形式
- [remainingTextFieldCharacterCountMany]，"many"形式
- [remainingTextFieldCharacterCountOther]，"other"形式

### remainingTextFieldCharacterCountMany

无设置器（no setter）
[remainingTextFieldCharacterCount] 的"many"形式。

此形式为可选。

另请参阅：

- [remainingTextFieldCharacterCountZero]，"zero"形式
- [remainingTextFieldCharacterCountOne]，"one"形式
- [remainingTextFieldCharacterCountTwo]，"two"形式
- [remainingTextFieldCharacterCountFew]，"few"形式
- [remainingTextFieldCharacterCountMany]，"many"形式
- [remainingTextFieldCharacterCountOther]，"other"形式

### remainingTextFieldCharacterCountOne

无设置器（no setter）
[remainingTextFieldCharacterCount] 的"one"形式。

此形式为可选。

另请参阅：

- [remainingTextFieldCharacterCountZero]，"zero"形式
- [remainingTextFieldCharacterCountOne]，"one"形式
- [remainingTextFieldCharacterCountTwo]，"two"形式
- [remainingTextFieldCharacterCountFew]，"few"形式
- [remainingTextFieldCharacterCountMany]，"many"形式
- [remainingTextFieldCharacterCountOther]，"other"形式

### remainingTextFieldCharacterCountOther

无设置器（no setter）
[remainingTextFieldCharacterCount] 的"other"形式。

此形式为必需。

另请参阅：

- [remainingTextFieldCharacterCountZero]，"zero"形式
- [remainingTextFieldCharacterCountOne]，"one"形式
- [remainingTextFieldCharacterCountTwo]，"two"形式
- [remainingTextFieldCharacterCountFew]，"few"形式
- [remainingTextFieldCharacterCountMany]，"many"形式
- [remainingTextFieldCharacterCountOther]，"other"形式

### remainingTextFieldCharacterCountTwo

无设置器（no setter）
[remainingTextFieldCharacterCount] 的"two"形式。

此形式为可选。

另请参阅：

- [remainingTextFieldCharacterCountZero]，"zero"形式
- [remainingTextFieldCharacterCountOne]，"one"形式
- [remainingTextFieldCharacterCountTwo]，"two"形式
- [remainingTextFieldCharacterCountFew]，"few"形式
- [remainingTextFieldCharacterCountMany]，"many"形式
- [remainingTextFieldCharacterCountOther]，"other"形式

### remainingTextFieldCharacterCountZero

无设置器（no setter）
[remainingTextFieldCharacterCount] 的"zero"形式。

此形式为可选。

另请参阅：

- [remainingTextFieldCharacterCountZero]，"zero"形式
- [remainingTextFieldCharacterCountOne]，"one"形式
- [remainingTextFieldCharacterCountTwo]，"two"形式
- [remainingTextFieldCharacterCountFew]，"few"形式
- [remainingTextFieldCharacterCountMany]，"many"形式
- [remainingTextFieldCharacterCountOther]，"other"形式

### scrimOnTapHintRaw

无设置器（no setter）
[scrimOnTapHint] 的原始版本，字符串中逐字保留 `$modalRouteContentName`。

### selectedRowCountTitleFew

无设置器（no setter）
[selectedRowCountTitle] 的"few"形式。

此形式为可选。

另请参阅：

- [selectedRowCountTitleZero]，"zero"形式
- [selectedRowCountTitleOne]，"one"形式
- [selectedRowCountTitleTwo]，"two"形式
- [selectedRowCountTitleMany]，"many"形式
- [selectedRowCountTitleOther]，"other"形式

### selectedRowCountTitleMany

无设置器（no setter）
[selectedRowCountTitle] 的"many"形式。

此形式为可选。

另请参阅：

- [selectedRowCountTitleZero]，"zero"形式
- [selectedRowCountTitleOne]，"one"形式
- [selectedRowCountTitleTwo]，"two"形式
- [selectedRowCountTitleFew]，"few"形式
- [selectedRowCountTitleOther]，"other"形式

### selectedRowCountTitleOne

无设置器（no setter）
[selectedRowCountTitle] 的"one"形式。

此形式为可选。

另请参阅：

- [selectedRowCountTitleZero]，"zero"形式
- [selectedRowCountTitleTwo]，"two"形式
- [selectedRowCountTitleFew]，"few"形式
- [selectedRowCountTitleMany]，"many"形式
- [selectedRowCountTitleOther]，"other"形式

### selectedRowCountTitleOther

无设置器（no setter）
[selectedRowCountTitle] 的"other"形式。

此形式为必需。

另请参阅：

- [selectedRowCountTitleZero]，"zero"形式
- [selectedRowCountTitleOne]，"one"形式
- [selectedRowCountTitleTwo]，"two"形式
- [selectedRowCountTitleFew]，"few"形式
- [selectedRowCountTitleMany]，"many"形式

### selectedRowCountTitleTwo

无设置器（no setter）
[selectedRowCountTitle] 的"two"形式。

此形式为可选。

另请参阅：

- [selectedRowCountTitleZero]，"zero"形式
- [selectedRowCountTitleOne]，"one"形式
- [selectedRowCountTitleFew]，"few"形式
- [selectedRowCountTitleMany]，"many"形式
- [selectedRowCountTitleOther]，"other"形式

### selectedRowCountTitleZero

无设置器（no setter）
[selectedRowCountTitle] 的"zero"形式。

此形式为可选。

另请参阅：

- [selectedRowCountTitleOne]，"one"形式
- [selectedRowCountTitleTwo]，"two"形式
- [selectedRowCountTitleFew]，"few"形式
- [selectedRowCountTitleMany]，"many"形式
- [selectedRowCountTitleOther]，"other"形式

### tabLabelRaw

无设置器（no setter）
[tabLabel] 的原始版本，字符串中逐字保留 `$tabIndex` 和 `$tabCount`。

### timeOfDayFormatRaw

无设置器（no setter）
[timeOfDayFormat] 所使用的格式。

## 实例方法

### timeOfDayFormat

```dart
TimeOfDayFormat timeOfDayFormat({
  bool alwaysUse24HourFormat = false,
})
```

override
对应以下受支持模式之一的 [TimeOfDayFormat]：

- `HH:mm`
- `HH.mm`
- `HH 'h' mm`
- `HH:mm น.`
- `H:mm`
- `h:mm a`
- `a h:mm`
- `ah:mm`

另请参阅：

- <http://demo.icu-project.org/icu-bin/locexp?d_=en&_=en_US>，展示了 `en_US` 语言区域所用的短时间格式模式。
