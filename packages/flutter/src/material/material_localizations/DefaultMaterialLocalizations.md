---
title: DefaultMaterialLocalizations
slug: DefaultMaterialLocalizations-class
---

US English strings for the material widgets.

See also:

- [GlobalMaterialLocalizations], which provides material localizations for many languages.
- [MaterialApp.localizationsDelegates], which automatically includes [DefaultMaterialLocalizations.delegate] by default.

## 构造函数

### new

```dart
const DefaultMaterialLocalizations()
```

Constructs an object that defines the material widgets' localized strings for US English (only).

[LocalizationsDelegate] implementations typically call the static [load] function, rather than constructing this class directly.

## 静态属性

### delegate
A [LocalizationsDelegate] that uses [DefaultMaterialLocalizations.load] to create an instance of this class.

[MaterialApp] automatically adds this value to [MaterialApp.localizationsDelegates].

## 静态方法

### load

```dart
Future<MaterialLocalizations> load(Locale locale)
```

Creates an object that provides US English resource values for the material library widgets.

The [locale] parameter is ignored.

This method is typically used to create a [LocalizationsDelegate]. The [MaterialApp] does so by default.

