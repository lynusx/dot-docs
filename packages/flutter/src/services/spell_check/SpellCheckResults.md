---
title: SpellCheckResults
slug: SpellCheckResults-class
---

A data structure grouping together the [SuggestionSpan]s and related text of results returned by a spell checker.

## 构造函数

### new

```dart
const SpellCheckResults(
  String spellCheckedText,
  List<SuggestionSpan> suggestionSpans,
)
```

Creates results based off those received by spell checking some text input.

## 实例属性

### spellCheckedText
The text that the [suggestionSpans] correspond to.

### suggestionSpans
The spell check results of the [spellCheckedText].

See also:

- [SuggestionSpan], the ranges of misspelled text and corresponding replacement suggestions.

