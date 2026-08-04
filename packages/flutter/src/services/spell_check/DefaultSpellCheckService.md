---
title: DefaultSpellCheckService
slug: DefaultSpellCheckService-class
---

The service used by default to fetch spell check results for text input.

Any widget may use this service to spell check text by calling `fetchSpellCheckSuggestions(locale, text)` with an instance of this class. This is currently only supported by Android and iOS.

See also:

- [SpellCheckService], the service that this implements that may be overridden for use by [EditableText].
- [EditableText], which may use this service to fetch results.

## 构造函数

### new

```dart
DefaultSpellCheckService()
```

Creates service to spell check text input by default via communication over the spell check [MethodChannel].

## 静态方法

### mergeResults

```dart
List<SuggestionSpan> mergeResults(
  List<SuggestionSpan> oldResults,
  List<SuggestionSpan> newResults,
)
```

Merges two lists of spell check [SuggestionSpan]s.

Used in cases where the text has not changed, but the spell check results received from the shell side have. This case is caused by IMEs (GBoard, for instance) that ignore the composing region when spell checking text.

Assumes that the lists provided as parameters are sorted by range start and that both list of [SuggestionSpan]s apply to the same text.

## 实例属性

### lastSavedResults
The last received results from the shell side.

### spellCheckChannel
The channel used to communicate with the shell side to complete spell check requests.

