---
title: Locale
slug: Locale-class
---

An identifier used to select a user's language and formatting preferences.

This represents a [Unicode Language Identifier](https://www.unicode.org/reports/tr35/#Unicode_language_identifier) (i.e. without Locale extensions), except variants are not supported.

Locales are canonicalized according to the "preferred value" entries in the [IANA Language Subtag Registry](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry). For example, `const Locale('he')` and `const Locale('iw')` are equal and both have the [languageCode] `he`, because `iw` is a deprecated language subtag that was replaced by the subtag `he`.

See also:

- [PlatformDispatcher.locale], which specifies the system's currently selected [Locale].

## 构造函数

### new

```dart
const Locale(String _languageCode, [String? _countryCode])
```

Creates a new Locale object. The first argument is the primary language subtag, the second is the region (also referred to as 'country') subtag.

For example:

```dart
const Locale swissFrench = Locale('fr', 'CH');
const Locale canadianFrench = Locale('fr', 'CA');
```

The primary language subtag must not be null. The region subtag is optional. When there is no region/country subtag, the parameter should be omitted or passed `null` instead of an empty-string.

The subtag values are _case sensitive_ and must be one of the valid subtags according to CLDR supplemental data: [language](https://github.com/unicode-org/cldr/blob/master/common/validity/language.xml), [region](https://github.com/unicode-org/cldr/blob/master/common/validity/region.xml). The primary language subtag must be at least two and at most eight lowercase letters, but not four letters. The region subtag must be two uppercase letters or three digits. See the [Unicode Language Identifier](https://www.unicode.org/reports/tr35/#Unicode_language_identifier) specification.

Validity is not checked by default, but some methods may throw away invalid data.

See also:

- [Locale.fromSubtags], which also allows a [scriptCode] to be specified.

### fromSubtags

```dart
const Locale.fromSubtags({
  String languageCode = 'und',
  String? scriptCode,
  String? countryCode,
})
```

Creates a new Locale object.

The keyword arguments specify the subtags of the Locale.

The subtag values are _case sensitive_ and must be valid subtags according to CLDR supplemental data: [language](https://github.com/unicode-org/cldr/blob/master/common/validity/language.xml), [script](https://github.com/unicode-org/cldr/blob/master/common/validity/script.xml) and [region](https://github.com/unicode-org/cldr/blob/master/common/validity/region.xml) for each of languageCode, scriptCode and countryCode respectively.

The [languageCode] subtag is optional. When there is no language subtag, the parameter should be omitted or set to "und". When not supplied, the [languageCode] defaults to "und", an undefined language code.

The [countryCode] subtag is optional. When there is no country subtag, the parameter should be omitted or passed `null` instead of an empty-string.

Validity is not checked by default, but some methods may throw away invalid data.

## 实例属性

### countryCode
no setter
The region subtag for the locale.

This may be null, indicating that there is no specified region subtag.

This is expected to be string registered in the [IANA Language Subtag Registry](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) with the type "region". The string specified must match the case of the string in the registry.

Region subtags that are deprecated in the registry and have a preferred code are changed to their preferred code. For example, `const Locale('de', 'DE')` and `const Locale('de', 'DD')` are equal, and both have the [countryCode] `DE`, because `DD` is a deprecated language subtag that was replaced by the subtag `DE`.

See also:

- [Locale.fromSubtags], which describes the conventions for creating [Locale] objects.

### languageCode
no setter
The primary language subtag for the locale.

This must not be null. It may be 'und', representing 'undefined'.

This is expected to be string registered in the [IANA Language Subtag Registry](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) with the type "language". The string specified must match the case of the string in the registry.

Language subtags that are deprecated in the registry and have a preferred code are changed to their preferred code. For example, `const Locale('he')` and `const Locale('iw')` are equal, and both have the [languageCode] `he`, because `iw` is a deprecated language subtag that was replaced by the subtag `he`.

This must be a valid Unicode Language subtag as listed in [Unicode CLDR supplemental data](https://github.com/unicode-org/cldr/blob/master/common/validity/language.xml).

See also:

- [Locale.fromSubtags], which describes the conventions for creating [Locale] objects.

### scriptCode
The script subtag for the locale.

This may be null, indicating that there is no specified script subtag.

This must be a valid Unicode Language Identifier script subtag as listed in [Unicode CLDR supplemental data](https://github.com/unicode-org/cldr/blob/master/common/validity/script.xml).

See also:

- [Locale.fromSubtags], which describes the conventions for creating [Locale] objects.

## 实例方法

### toLanguageTag

```dart
String toLanguageTag()
```

Returns a syntactically valid Unicode BCP47 Locale Identifier.

Some examples of such identifiers: "en", "es-419", "hi-Deva-IN" and "zh-Hans-CN". See http://www.unicode.org/reports/tr35/ for technical details.

### toString

```dart
String toString()
```

override
Returns a string representing the locale.

This identifier happens to be a valid Unicode Locale Identifier using underscores as separator, however it is intended to be used for debugging purposes only. For parsable results, use [toLanguageTag] instead.

