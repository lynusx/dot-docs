---
title: SuggestionSpan
slug: SuggestionSpan-class
---

A data structure representing a range of misspelled text and the suggested replacements for this range.

For example, one [SuggestionSpan] of the [List<SuggestionSpan>] suggestions of the [SpellCheckResults] corresponding to "Hello, wrold!" may be:
```dart
SuggestionSpan suggestionSpan =
  const SuggestionSpan(
    TextRange(start: 7, end: 12),
    <String>['word', 'world', 'old'],
);
```

## 构造函数

### new

```dart
const SuggestionSpan(TextRange range, List<String> suggestions)
```

Creates a span representing a misspelled range of text and the replacements suggested by a spell checker.

The [range] and replacement [suggestions] must all not be null.

## 实例属性

### range
The misspelled range of text.

### suggestions
The alternate suggestions for the misspelled range of text.

