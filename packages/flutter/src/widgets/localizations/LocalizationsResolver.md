---
title: LocalizationsResolver
slug: LocalizationsResolver-class
---

A helper class used to manage localization resolution.

See also:
- [WidgetsApp], which utilizes [LocalizationsResolver] to handle locales.

## 构造函数

### new

```dart
LocalizationsResolver({
  required Iterable<Locale> supportedLocales,
  Locale? locale,
  LocaleListResolutionCallback? localeListResolutionCallback,
  LocaleResolutionCallback? localeResolutionCallback,
  Iterable<LocalizationsDelegate<Object?>>? localizationsDelegates,
})
```

Creates a [LocalizationsResolver] that determines the best-fit locale from the set of [supportedLocales].

If provided, locale resolution will attempt to use [locale] as the current locale rather than the system locale.

Locale resolution behavior can be overridden by providing [localeListResolutionCallback] or [localeResolutionCallback].

The delegates set via [localizationsDelegates] collectively define all of the localized resources for a [Localizations] widget.

See also:

- [LocalizationsResolver.localeListResolutionCallback] and [LocalizationsResolver.localeResolutionCallback] for more details on locale resolution behavior.
- [LocalizationsDelegate] for more details about providing localized resources to a [Localizations] widget.

## 实例属性

### locale
no setter
The currently resolved [Locale] based on the current platform locale and the provided set of [supportedLocales].

### localeListResolutionCallback
no setter
{@macro flutter.widgets.widgetsApp.localeListResolutionCallback}

See also:

- [basicLocaleListResolution], the default locale resolution algorithm.

### localeResolutionCallback
no setter
{@macro flutter.widgets.LocaleResolutionCallback}

### localizationsDelegates
no setter
{@macro flutter.widgets.widgetsApp.localizationsDelegates}

### supportedLocales
no setter
{@macro flutter.widgets.widgetsApp.supportedLocales}

See also:

- [localeResolutionCallback], an app callback that resolves the app's locale when the device's locale changes.
- [localizationsDelegates], which collectively define all of the localized resources used by this app.
- [basicLocaleListResolution], the default locale resolution algorithm.

## 实例方法

### update

```dart
void update({
  required Locale? locale,
  required LocaleListResolutionCallback? localeListResolutionCallback,
  required LocaleResolutionCallback? localeResolutionCallback,
  required Iterable<LocalizationsDelegate<Object?>>? localizationsDelegates,
  required Iterable<Locale> supportedLocales,
})
```

Replace one or more of the properties used for localization resolution and re-resolve the locale.

