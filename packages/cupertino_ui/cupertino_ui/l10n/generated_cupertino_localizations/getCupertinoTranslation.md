---
title: getCupertinoTranslation
slug: getCupertinoTranslation-function
---

```dart
GlobalCupertinoLocalizations? getCupertinoTranslation(
  Locale locale,
  intl.DateFormat fullYearFormat,
  intl.DateFormat dayFormat,
  intl.DateFormat weekdayFormat,
  intl.DateFormat mediumDateFormat,
  intl.DateFormat singleDigitHourFormat,
  intl.DateFormat singleDigitMinuteFormat,
  intl.DateFormat doubleDigitMinuteFormat,
  intl.DateFormat singleDigitSecondFormat,
  intl.NumberFormat decimalFormat,
)
```

Creates a [GlobalCupertinoLocalizations] instance for the given `locale`.

All of the function's arguments except `locale` will be passed to the [ GlobalCupertinoLocalizations] constructor. (The `localeName` argument of that constructor is specified by the actual subclass constructor by this function.)

The following locales are supported by this package:

{@template cupertino_ui.localizations.languages}

- `af` - Afrikaans
- `am` - Amharic
- `ar` - Arabic
- `as` - Assamese
- `az` - Azerbaijani
- `be` - Belarusian
- `bg` - Bulgarian
- `bn` - Bengali Bangla
- `bo` - Tibetan
- `bs` - Bosnian
- `ca` - Catalan Valencian
- `cs` - Czech
- `cy` - Welsh
- `da` - Danish
- `de` - German (plus one country variation)
- `el` - Modern Greek
- `en` - English (plus 8 country variations)
- `es` - Spanish Castilian (plus 20 country variations)
- `et` - Estonian
- `eu` - Basque
- `fa` - Persian
- `fi` - Finnish
- `fil` - Filipino Pilipino
- `fr` - French (plus one country variation)
- `ga` - Irish
- `gl` - Galician
- `gsw` - Swiss German Alemannic Alsatian
- `gu` - Gujarati
- `he` - Hebrew
- `hi` - Hindi
- `hr` - Croatian
- `hu` - Hungarian
- `hy` - Armenian
- `id` - Indonesian
- `is` - Icelandic
- `it` - Italian
- `ja` - Japanese
- `ka` - Georgian
- `kk` - Kazakh
- `km` - Khmer Central Khmer
- `kn` - Kannada
- `ko` - Korean
- `ky` - Kirghiz Kyrgyz
- `lo` - Lao
- `lt` - Lithuanian
- `lv` - Latvian
- `mk` - Macedonian
- `ml` - Malayalam
- `mn` - Mongolian
- `mr` - Marathi
- `ms` - Malay
- `my` - Burmese
- `nb` - Norwegian Bokmål
- `ne` - Nepali
- `nl` - Dutch Flemish
- `no` - Norwegian
- `or` - Oriya
- `pa` - Panjabi Punjabi
- `pl` - Polish
- `pt` - Portuguese (plus one country variation)
- `ro` - Romanian Moldavian Moldovan
- `ru` - Russian
- `si` - Sinhala Sinhalese
- `sk` - Slovak
- `sl` - Slovenian
- `sq` - Albanian
- `sr` - Serbian (plus 2 scripts)
- `sv` - Swedish
- `sw` - Swahili
- `ta` - Tamil
- `te` - Telugu
- `th` - Thai
- `tl` - Tagalog
- `tr` - Turkish
- `ug` - Uighur Uyghur
- `uk` - Ukrainian
- `ur` - Urdu
- `uz` - Uzbek
- `vi` - Vietnamese
- `zh` - Chinese (plus 2 country variations and 2 scripts)
- `zu` - Zulu
  {@endtemplate}

Generally speaking, this method is only intended to be used by [GlobalCupertinoLocalizations.delegate].
