---
title: DefaultWidgetsLocalizations
slug: DefaultWidgetsLocalizations-class
---

US English localizations for the widgets library.

See also:

- [GlobalWidgetsLocalizations], which provides widgets localizations for many languages.
- [WidgetsApp.localizationsDelegates], which automatically includes [DefaultWidgetsLocalizations.delegate] by default.

## 构造函数

### new

```dart
const DefaultWidgetsLocalizations()
```

Construct an object that defines the localized values for the widgets library for US English (only).

[LocalizationsDelegate] implementations typically call the static [load]

## 静态属性

### delegate
A [LocalizationsDelegate] that uses [DefaultWidgetsLocalizations.load] to create an instance of this class.

[WidgetsApp] automatically adds this value to [WidgetsApp.localizationsDelegates].

## 静态方法

### load

```dart
Future<WidgetsLocalizations> load(Locale locale)
```

Creates an object that provides US English resource values for the lowest levels of the widgets library.

The [locale] parameter is ignored.

This method is typically used to create a [LocalizationsDelegate]. The [WidgetsApp] does so by default.

