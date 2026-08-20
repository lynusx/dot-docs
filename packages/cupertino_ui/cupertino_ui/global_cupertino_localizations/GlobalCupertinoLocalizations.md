---
title: GlobalCupertinoLocalizations
slug: GlobalCupertinoLocalizations-class
---

Implementation of localized strings for Cupertino widgets using the `intl` package for date and time formatting.

Further localization of strings beyond date time formatting are provided by language specific subclasses of [GlobalCupertinoLocalizations].

## Supported languages

This class supports locales with the following [Locale.languageCode]s:

{@macro flutter.localizations.cupertino.languages}

This list is available programmatically via [kCupertinoSupportedLanguages].

## Sample code

To include the localizations provided by this class in a [CupertinoApp], add [GlobalCupertinoLocalizations.delegates] to [CupertinoApp.localizationsDelegates], and specify the locales your app supports with [CupertinoApp.supportedLocales]:

```dart
const CupertinoApp(
  localizationsDelegates: GlobalCupertinoLocalizations.delegates,
  supportedLocales: <Locale>[
    Locale('en', 'US'), // American English
    Locale('he', 'IL'), // Israeli Hebrew
    // ...
  ],
  // ...
)
```

See also:

- [DefaultCupertinoLocalizations], which provides US English localizations for Cupertino widgets.

## 构造函数

### new

```dart
const GlobalCupertinoLocalizations({
  required String _localeName,
  required intl.DateFormat _fullYearFormat,
  required intl.DateFormat _dayFormat,
  required intl.DateFormat _weekdayFormat,
  required intl.DateFormat _mediumDateFormat,
  required intl.DateFormat _singleDigitHourFormat,
  required intl.DateFormat _singleDigitMinuteFormat,
  required intl.DateFormat _doubleDigitMinuteFormat,
  required intl.DateFormat _singleDigitSecondFormat,
  required intl.NumberFormat _decimalFormat,
})
```

Initializes an object that defines the Cupertino widgets' localized strings for the given `localeName`.

The remaining '*Format' arguments uses the intl package to provide [DateFormat] configurations for the `localeName`.

## 静态属性

### delegate

A [LocalizationsDelegate] for [CupertinoLocalizations].

Most internationalized apps will use [GlobalCupertinoLocalizations.delegates] as the value of [CupertinoApp.localizationsDelegates] to include the localizations for both the cupertino and widget libraries.

### delegates

A value for [CupertinoApp.localizationsDelegates] that's typically used by internationalized apps.

## Sample code

To include the localizations provided by this class and by [GlobalWidgetsLocalizations] in a [CupertinoApp], use [GlobalCupertinoLocalizations.delegates] as the value of [CupertinoApp.localizationsDelegates], and specify the locales your app supports with [CupertinoApp.supportedLocales]:

```dart
const CupertinoApp(
  localizationsDelegates: GlobalCupertinoLocalizations.delegates,
  supportedLocales: <Locale>[
    Locale('en', 'US'), // English
    Locale('he', 'IL'), // Hebrew
  ],
  // ...
)
```

## 实例属性

### datePickerDateOrderString

no setter
A string describing the [DatePickerDateOrder] enum value.

Subclasses should provide this string value based on the ARB file for the locale.

See also:

- [datePickerDateOrder], which provides the [DatePickerDateOrder] enum value for [CupertinoLocalizations] based on this string value

### datePickerDateTimeOrderString

no setter
A string describing the [DatePickerDateTimeOrder] enum value.

Subclasses should provide this string value based on the ARB file for the locale.

See also:

- [datePickerDateTimeOrder], which provides the [DatePickerDateTimeOrder] enum value for [CupertinoLocalizations] based on this string value.

### datePickerHourSemanticsLabelFew

no setter
Subclasses should provide the optional few pluralization of [datePickerHourSemanticsLabel] based on the ARB file.

### datePickerHourSemanticsLabelMany

no setter
Subclasses should provide the optional many pluralization of [datePickerHourSemanticsLabel] based on the ARB file.

### datePickerHourSemanticsLabelOne

no setter
Subclasses should provide the optional one pluralization of [datePickerHourSemanticsLabel] based on the ARB file.

### datePickerHourSemanticsLabelOther

no setter
Subclasses should provide the required other pluralization of [datePickerHourSemanticsLabel] based on the ARB file.

### datePickerHourSemanticsLabelTwo

no setter
Subclasses should provide the optional two pluralization of [datePickerHourSemanticsLabel] based on the ARB file.

### datePickerHourSemanticsLabelZero

no setter
Subclasses should provide the optional zero pluralization of [datePickerHourSemanticsLabel] based on the ARB file.

### datePickerMinuteSemanticsLabelFew

no setter
Subclasses should provide the optional few pluralization of [datePickerMinuteSemanticsLabel] based on the ARB file.

### datePickerMinuteSemanticsLabelMany

no setter
Subclasses should provide the optional many pluralization of [datePickerMinuteSemanticsLabel] based on the ARB file.

### datePickerMinuteSemanticsLabelOne

no setter
Subclasses should provide the optional one pluralization of [datePickerMinuteSemanticsLabel] based on the ARB file.

### datePickerMinuteSemanticsLabelOther

no setter
Subclasses should provide the required other pluralization of [datePickerMinuteSemanticsLabel] based on the ARB file.

### datePickerMinuteSemanticsLabelTwo

no setter
Subclasses should provide the optional two pluralization of [datePickerMinuteSemanticsLabel] based on the ARB file.

### datePickerMinuteSemanticsLabelZero

no setter
Subclasses should provide the optional zero pluralization of [datePickerMinuteSemanticsLabel] based on the ARB file.

### tabSemanticsLabelRaw

no setter
The raw version of [tabSemanticsLabel], with `$tabIndex` and `$tabCount` verbatim in the string.

### timerPickerHourLabelFew

no setter
Subclasses should provide the optional few pluralization of [timerPickerHourLabel] based on the ARB file.

### timerPickerHourLabelMany

no setter
Subclasses should provide the optional many pluralization of [timerPickerHourLabel] based on the ARB file.

### timerPickerHourLabelOne

no setter
Subclasses should provide the optional one pluralization of [timerPickerHourLabel] based on the ARB file.

### timerPickerHourLabelOther

no setter
Subclasses should provide the required other pluralization of [timerPickerHourLabel] based on the ARB file.

### timerPickerHourLabelTwo

no setter
Subclasses should provide the optional two pluralization of [timerPickerHourLabel] based on the ARB file.

### timerPickerHourLabelZero

no setter
Subclasses should provide the optional zero pluralization of [timerPickerHourLabel] based on the ARB file.

### timerPickerMinuteLabelFew

no setter
Subclasses should provide the optional few pluralization of [timerPickerMinuteLabel] based on the ARB file.

### timerPickerMinuteLabelMany

no setter
Subclasses should provide the optional many pluralization of [timerPickerMinuteLabel] based on the ARB file.

### timerPickerMinuteLabelOne

no setter
Subclasses should provide the optional one pluralization of [timerPickerMinuteLabel] based on the ARB file.

### timerPickerMinuteLabelOther

no setter
Subclasses should provide the required other pluralization of [timerPickerMinuteLabel] based on the ARB file.

### timerPickerMinuteLabelTwo

no setter
Subclasses should provide the optional two pluralization of [timerPickerMinuteLabel] based on the ARB file.

### timerPickerMinuteLabelZero

no setter
Subclasses should provide the optional zero pluralization of [timerPickerMinuteLabel] based on the ARB file.

### timerPickerSecondLabelFew

no setter
Subclasses should provide the optional few pluralization of [timerPickerSecondLabel] based on the ARB file.

### timerPickerSecondLabelMany

no setter
Subclasses should provide the optional many pluralization of [timerPickerSecondLabel] based on the ARB file.

### timerPickerSecondLabelOne

no setter
Subclasses should provide the optional one pluralization of [timerPickerSecondLabel] based on the ARB file.

### timerPickerSecondLabelOther

no setter
Subclasses should provide the required other pluralization of [timerPickerSecondLabel] based on the ARB file.

### timerPickerSecondLabelTwo

no setter
Subclasses should provide the optional two pluralization of [timerPickerSecondLabel] based on the ARB file.

### timerPickerSecondLabelZero

no setter
Subclasses should provide the optional zero pluralization of [timerPickerSecondLabel] based on the ARB file.
