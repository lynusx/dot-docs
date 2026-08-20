---
title: DefaultCupertinoLocalizations
slug: DefaultCupertinoLocalizations-class
---

US English strings for the Cupertino widgets.

## 构造函数

### new

```dart
const DefaultCupertinoLocalizations()
```

Constructs an object that defines the cupertino widgets' localized strings for US English (only).

[LocalizationsDelegate] implementations typically call the static [load] function, rather than constructing this class directly.

## 静态属性

### delegate

A [LocalizationsDelegate] that uses [DefaultCupertinoLocalizations.load] to create an instance of this class.

## 静态方法

### load

```dart
Future<CupertinoLocalizations> load(Locale locale)
```

Creates an object that provides US English resource values for the cupertino library widgets.

The [locale] parameter is ignored.

This method is typically used to create a [LocalizationsDelegate].
