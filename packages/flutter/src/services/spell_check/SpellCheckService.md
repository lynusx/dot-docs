---
title: SpellCheckService
slug: SpellCheckService-class
---

Determines how spell check results are received for text input.

## 实例方法

### fetchSpellCheckSuggestions

```dart
Future<List<SuggestionSpan>?> fetchSpellCheckSuggestions(
  Locale locale,
  String text,
)
```

Facilitates a spell check request.

Returns a [Future] that resolves with a [List] of [SuggestionSpan]s for all misspelled words in the given [String] for the given [Locale].

A return value that resolves to null indicates that fetching the spell check suggestions was unsuccessful. If fetching the suggestions succeeded but none were found, the [Future] should resolve to an empty list.

