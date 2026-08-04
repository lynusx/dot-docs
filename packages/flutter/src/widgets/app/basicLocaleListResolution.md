---
title: basicLocaleListResolution
slug: basicLocaleListResolution-function
---

```dart
Locale basicLocaleListResolution(
  List<Locale>? preferredLocales,
  Iterable<Locale> supportedLocales,
)
```

The default locale resolution algorithm.

Custom resolution algorithms can be provided through [WidgetsApp.localeListResolutionCallback] or [WidgetsApp.localeResolutionCallback].

When no custom locale resolution algorithms are provided or if both fail to resolve, Flutter will default to calling this algorithm.

This algorithm prioritizes speed at the cost of slightly less appropriate resolutions for edge cases.

This algorithm will resolve to the earliest preferred locale that matches the most fields, prioritizing in the order of perfect match, languageCode+countryCode, languageCode+scriptCode, languageCode-only.

In the case where a locale is matched by languageCode-only and is not the default (first) locale, the next preferred locale with a perfect match can supersede the languageCode-only match if it exists.

When a preferredLocale matches more than one supported locale, it will resolve to the first matching locale listed in the supportedLocales.

When all preferred locales have been exhausted without a match, the first countryCode only match will be returned.

When no match at all is found, the first (default) locale in [supportedLocales] will be returned.

To summarize, the main matching priority is:

1. [Locale.languageCode], [Locale.scriptCode], and [Locale.countryCode] 2. [Locale.languageCode] and [Locale.scriptCode] only 3. [Locale.languageCode] and [Locale.countryCode] only 4. [Locale.languageCode] only (with caveats, see above) 5. [Locale.countryCode] only when all [preferredLocales] fail to match 6. Returns the first element of [supportedLocales] as a fallback

This algorithm does not take language distance (how similar languages are to each other) into account, and will not handle edge cases such as resolving `de` to `fr` rather than `zh` when `de` is not supported and `zh` is listed before `fr` (German is closer to French than Chinese).

