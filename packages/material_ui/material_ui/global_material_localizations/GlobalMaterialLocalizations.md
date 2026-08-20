---
title: GlobalMaterialLocalizations
slug: GlobalMaterialLocalizations-class
---

Implementation of localized strings for the material widgets using the `intl` package for date and time formatting.

## Supported languages

This class supports locales with the following [Locale.languageCode]s:

{@macro flutter.localizations.material.languages}

This list is available programmatically via [kMaterialSupportedLanguages].

## Sample code

To include the localizations provided by this class in a [MaterialApp], add [GlobalMaterialLocalizations.delegates] to [MaterialApp.localizationsDelegates], and specify the locales your app supports with [MaterialApp.supportedLocales]:

```dart
const MaterialApp(
  localizationsDelegates: GlobalMaterialLocalizations.delegates,
  supportedLocales: <Locale>[
    Locale('en', 'US'), // American English
    Locale('he', 'IL'), // Israeli Hebrew
    // ...
  ],
  // ...
)
```

## Overriding translations

To create a translation that's similar to an existing language's translation but has slightly different strings, subclass the relevant translation directly and then create a [LocalizationsDelegate<MaterialLocalizations>] subclass to define how to load it.

Avoid subclassing an unrelated language (for example, subclassing [MaterialLocalizationEn] and then passing a non-English `localeName` to the constructor). Doing so will cause confusion for locale-specific behaviors; in particular, translations that use the `localeName` for determining how to pluralize will end up doing invalid things. Subclassing an existing language's translations is only suitable for making small changes to the existing strings. For providing a new language entirely, implement [MaterialLocalizations] directly.

See also:

- The Flutter Internationalization Tutorial, <https://flutter.dev/to/internationalization/>.
- [DefaultMaterialLocalizations], which only provides US English translations.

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

Initializes an object that defines the material widgets' localized strings for the given `locale`.

The arguments are used for further runtime localization of data, specifically for selecting plurals, date and time formatting, and number formatting. They correspond to the following values:

1. The string that would be returned by [Intl.canonicalizedLocale] for the locale. 2. The [DateFormat] for [formatYear]. 3. The [DateFormat] for [formatShortDate]. 4. The [DateFormat] for [formatMediumDate]. 5. The [DateFormat] for [formatFullDate]. 6. The [DateFormat] for [formatMonthYear]. 7. The [DateFormat] for [formatShortMonthDay]. 8. The [NumberFormat] for [formatDecimal] (also used by [formatHour] and [formatTimeOfDay] when [timeOfDayFormat] doesn't use [HourFormat.HH]). 9. The [NumberFormat] for [formatHour] and the hour part of [formatTimeOfDay] when [timeOfDayFormat] uses [HourFormat.HH], and for [formatMinute] and the minute part of [formatTimeOfDay].

The [narrowWeekdays] and [firstDayOfWeekIndex] properties use the values from the [intl.DateFormat] used by [formatFullDate].

## 静态属性

### delegate

A [LocalizationsDelegate] for [MaterialLocalizations].

Most internationalized apps will use [GlobalMaterialLocalizations.delegates] as the value of [MaterialApp.localizationsDelegates] to include the localizations for both the material and widget libraries.

### delegates

A value for [MaterialApp.localizationsDelegates] that's typically used by internationalized apps.

## Sample code

To include the localizations provided by this class and by [GlobalWidgetsLocalizations] in a [MaterialApp], use [GlobalMaterialLocalizations.delegates] as the value of [MaterialApp.localizationsDelegates], and specify the locales your app supports with [MaterialApp.supportedLocales]:

```dart
const MaterialApp(
  localizationsDelegates: GlobalMaterialLocalizations.delegates,
  supportedLocales: <Locale>[
    Locale('en', 'US'), // English
    Locale('he', 'IL'), // Hebrew
  ],
  // ...
)
```

## 实例属性

### aboutListTileTitleRaw

no setter
The raw version of [aboutListTileTitle], with `$applicationName` verbatim in the string.

### dateRangeEndDateSemanticLabelRaw

no setter
The raw version of [dateRangeEndDateSemanticLabel], with `$fullDate` verbatim in the string.

### dateRangeStartDateSemanticLabelRaw

no setter
The raw version of [dateRangeStartDateSemanticLabel], with `$formattedDate` verbatim in the string.

### licensesPackageDetailTextFew

no setter
The "few" form of [licensesPackageDetailText].

This form is optional.

See also:

- [licensesPackageDetailTextZero], the "zero" form
- [licensesPackageDetailTextOne], the "one" form
- [licensesPackageDetailTextTwo], the "two" form
- [licensesPackageDetailTextFew], the "few" form
- [licensesPackageDetailTextMany], the "many" form
- [licensesPackageDetailTextOther], the "other" form

### licensesPackageDetailTextMany

no setter
The "many" form of [licensesPackageDetailText].

This form is optional.

See also:

- [licensesPackageDetailTextZero], the "zero" form
- [licensesPackageDetailTextOne], the "one" form
- [licensesPackageDetailTextTwo], the "two" form
- [licensesPackageDetailTextFew], the "few" form
- [licensesPackageDetailTextMany], the "many" form
- [licensesPackageDetailTextOther], the "other" form

### licensesPackageDetailTextOne

no setter
The "one" form of [licensesPackageDetailText].

This form is optional.

See also:

- [licensesPackageDetailTextZero], the "zero" form
- [licensesPackageDetailTextOne], the "one" form
- [licensesPackageDetailTextTwo], the "two" form
- [licensesPackageDetailTextFew], the "few" form
- [licensesPackageDetailTextMany], the "many" form
- [licensesPackageDetailTextOther], the "other" form

### licensesPackageDetailTextOther

no setter
The "other" form of [licensesPackageDetailText].

This form is required.

See also:

- [licensesPackageDetailTextZero], the "zero" form
- [licensesPackageDetailTextOne], the "one" form
- [licensesPackageDetailTextTwo], the "two" form
- [licensesPackageDetailTextFew], the "few" form
- [licensesPackageDetailTextMany], the "many" form
- [licensesPackageDetailTextOther], the "other" form

### licensesPackageDetailTextTwo

no setter
The "two" form of [licensesPackageDetailText].

This form is optional.

See also:

- [licensesPackageDetailTextZero], the "zero" form
- [licensesPackageDetailTextOne], the "one" form
- [licensesPackageDetailTextTwo], the "two" form
- [licensesPackageDetailTextFew], the "few" form
- [licensesPackageDetailTextMany], the "many" form
- [licensesPackageDetailTextOther], the "other" form

### licensesPackageDetailTextZero

no setter
The "zero" form of [licensesPackageDetailText].

This form is optional.

See also:

- [licensesPackageDetailTextZero], the "zero" form
- [licensesPackageDetailTextOne], the "one" form
- [licensesPackageDetailTextTwo], the "two" form
- [licensesPackageDetailTextFew], the "few" form
- [licensesPackageDetailTextMany], the "many" form
- [licensesPackageDetailTextOther], the "other" form

### pageRowsInfoTitleApproximateRaw

no setter
The raw version of [pageRowsInfoTitle], with `$firstRow`, `$lastRow`' and `$rowCount` verbatim in the string, for the case where the value is approximate.

### pageRowsInfoTitleRaw

no setter
The raw version of [pageRowsInfoTitle], with `$firstRow`, `$lastRow`' and `$rowCount` verbatim in the string, for the case where the value is precise.

### remainingTextFieldCharacterCountFew

no setter
The "few" form of [remainingTextFieldCharacterCount].

This form is optional.

See also:

- [remainingTextFieldCharacterCountZero], the "zero" form
- [remainingTextFieldCharacterCountOne], the "one" form
- [remainingTextFieldCharacterCountTwo], the "two" form
- [remainingTextFieldCharacterCountFew], the "few" form
- [remainingTextFieldCharacterCountMany], the "many" form
- [remainingTextFieldCharacterCountOther], the "other" form

### remainingTextFieldCharacterCountMany

no setter
The "many" form of [remainingTextFieldCharacterCount].

This form is optional.

See also:

- [remainingTextFieldCharacterCountZero], the "zero" form
- [remainingTextFieldCharacterCountOne], the "one" form
- [remainingTextFieldCharacterCountTwo], the "two" form
- [remainingTextFieldCharacterCountFew], the "few" form
- [remainingTextFieldCharacterCountMany], the "many" form
- [remainingTextFieldCharacterCountOther], the "other" form

### remainingTextFieldCharacterCountOne

no setter
The "one" form of [remainingTextFieldCharacterCount].

This form is optional.

See also:

- [remainingTextFieldCharacterCountZero], the "zero" form
- [remainingTextFieldCharacterCountOne], the "one" form
- [remainingTextFieldCharacterCountTwo], the "two" form
- [remainingTextFieldCharacterCountFew], the "few" form
- [remainingTextFieldCharacterCountMany], the "many" form
- [remainingTextFieldCharacterCountOther], the "other" form

### remainingTextFieldCharacterCountOther

no setter
The "other" form of [remainingTextFieldCharacterCount].

This form is required.

See also:

- [remainingTextFieldCharacterCountZero], the "zero" form
- [remainingTextFieldCharacterCountOne], the "one" form
- [remainingTextFieldCharacterCountTwo], the "two" form
- [remainingTextFieldCharacterCountFew], the "few" form
- [remainingTextFieldCharacterCountMany], the "many" form
- [remainingTextFieldCharacterCountOther], the "other" form

### remainingTextFieldCharacterCountTwo

no setter
The "two" form of [remainingTextFieldCharacterCount].

This form is optional.

See also:

- [remainingTextFieldCharacterCountZero], the "zero" form
- [remainingTextFieldCharacterCountOne], the "one" form
- [remainingTextFieldCharacterCountTwo], the "two" form
- [remainingTextFieldCharacterCountFew], the "few" form
- [remainingTextFieldCharacterCountMany], the "many" form
- [remainingTextFieldCharacterCountOther], the "other" form

### remainingTextFieldCharacterCountZero

no setter
The "zero" form of [remainingTextFieldCharacterCount].

This form is optional.

See also:

- [remainingTextFieldCharacterCountZero], the "zero" form
- [remainingTextFieldCharacterCountOne], the "one" form
- [remainingTextFieldCharacterCountTwo], the "two" form
- [remainingTextFieldCharacterCountFew], the "few" form
- [remainingTextFieldCharacterCountMany], the "many" form
- [remainingTextFieldCharacterCountOther], the "other" form

### scrimOnTapHintRaw

no setter
The raw version of [scrimOnTapHint], with `$modalRouteContentName` verbatim in the string.

### selectedRowCountTitleFew

no setter
The "few" form of [selectedRowCountTitle].

This form is optional.

See also:

- [selectedRowCountTitleZero], the "zero" form
- [selectedRowCountTitleOne], the "one" form
- [selectedRowCountTitleTwo], the "two" form
- [selectedRowCountTitleMany], the "many" form
- [selectedRowCountTitleOther], the "other" form

### selectedRowCountTitleMany

no setter
The "many" form of [selectedRowCountTitle].

This form is optional.

See also:

- [selectedRowCountTitleZero], the "zero" form
- [selectedRowCountTitleOne], the "one" form
- [selectedRowCountTitleTwo], the "two" form
- [selectedRowCountTitleFew], the "few" form
- [selectedRowCountTitleOther], the "other" form

### selectedRowCountTitleOne

no setter
The "one" form of [selectedRowCountTitle].

This form is optional.

See also:

- [selectedRowCountTitleZero], the "zero" form
- [selectedRowCountTitleTwo], the "two" form
- [selectedRowCountTitleFew], the "few" form
- [selectedRowCountTitleMany], the "many" form
- [selectedRowCountTitleOther], the "other" form

### selectedRowCountTitleOther

no setter
The "other" form of [selectedRowCountTitle].

This form is required.

See also:

- [selectedRowCountTitleZero], the "zero" form
- [selectedRowCountTitleOne], the "one" form
- [selectedRowCountTitleTwo], the "two" form
- [selectedRowCountTitleFew], the "few" form
- [selectedRowCountTitleMany], the "many" form

### selectedRowCountTitleTwo

no setter
The "two" form of [selectedRowCountTitle].

This form is optional.

See also:

- [selectedRowCountTitleZero], the "zero" form
- [selectedRowCountTitleOne], the "one" form
- [selectedRowCountTitleFew], the "few" form
- [selectedRowCountTitleMany], the "many" form
- [selectedRowCountTitleOther], the "other" form

### selectedRowCountTitleZero

no setter
The "zero" form of [selectedRowCountTitle].

This form is optional.

See also:

- [selectedRowCountTitleOne], the "one" form
- [selectedRowCountTitleTwo], the "two" form
- [selectedRowCountTitleFew], the "few" form
- [selectedRowCountTitleMany], the "many" form
- [selectedRowCountTitleOther], the "other" form

### tabLabelRaw

no setter
The raw version of [tabLabel], with `$tabIndex` and `$tabCount` verbatim in the string.

### timeOfDayFormatRaw

no setter
The format to use for [timeOfDayFormat].

## 实例方法

### timeOfDayFormat

```dart
TimeOfDayFormat timeOfDayFormat({
  bool alwaysUse24HourFormat = false,
})
```

override
The [TimeOfDayFormat] corresponding to one of the following supported patterns:

- `HH:mm`
- `HH.mm`
- `HH 'h' mm`
- `HH:mm น.`
- `H:mm`
- `h:mm a`
- `a h:mm`
- `ah:mm`

See also:

- <http://demo.icu-project.org/icu-bin/locexp?d_=en&_=en_US>, which shows the short time pattern used in the `en_US` locale.
