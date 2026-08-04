---
title: PreviewLocalizationsData
slug: PreviewLocalizationsData-class
---

A collection of localization objects and callbacks for use in widget previews.

## 构造函数

### new

```dart
const PreviewLocalizationsData({
  Locale? locale,
  List<Locale> supportedLocales = const <Locale>[Locale('en', 'US')],
  Iterable<LocalizationsDelegate<Object?>>? localizationsDelegates,
  LocaleListResolutionCallback? localeListResolutionCallback,
  LocaleResolutionCallback? localeResolutionCallback,
})
```

Creates a collection of localization objects and callbacks for use in widget previews.

## 实例属性

### locale
{@macro flutter.widgets.widgetsApp.locale}

See also:

- [localeResolutionCallback], which can override the default [supportedLocales] matching algorithm.
- [localizationsDelegates], which collectively define all of the localized resources used by this preview.

### localeListResolutionCallback
{@macro flutter.widgets.widgetsApp.localeListResolutionCallback}

This callback considers the entire list of preferred locales.

This algorithm should be able to handle a null or empty list of preferred locales, which indicates Flutter has not yet received locale information from the platform.

See also:

- [basicLocaleListResolution], the default locale resolution algorithm.

### localeResolutionCallback
{@macro flutter.widgets.widgetsApp.localeListResolutionCallback}

This callback considers only the default locale, which is the first locale in the preferred locales list. It is preferred to set [localeListResolutionCallback] over [localeResolutionCallback] as it provides the full preferred locales list.

This algorithm should be able to handle a null locale, which indicates Flutter has not yet received locale information from the platform.

See also:

- [basicLocaleListResolution], the default locale resolution algorithm.

### localizationsDelegates
The delegates for this preview's [Localizations] widget.

The delegates collectively define all of the localized resources for this preview's [Localizations] widget.

### supportedLocales
{@macro flutter.widgets.widgetsApp.supportedLocales}

See also:

- [localeResolutionCallback], an app callback that resolves the app's locale when the device's locale changes.
- [localizationsDelegates], which collectively define all of the localized resources used by this app.
- [basicLocaleListResolution], the default locale resolution algorithm.

