---
title: SuggestionSpan
slug: SuggestionSpan-class
---

一种数据结构，表示一段拼写错误的文本范围，以及针对该范围的替换建议。

例如，对于 “Hello, wrold!” 对应的 [SpellCheckResults] 中 suggestions 列表（[List<SuggestionSpan>]）里的一个 [SuggestionSpan]，可能是这样的：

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

创建一个 span，表示一段拼写错误的文本范围，以及拼写检查器给出的替换建议。

[range] 和替换建议 [suggestions] 都不能为 null。

## 实例属性

### range

拼写错误的文本范围。

### suggestions

针对该拼写错误文本范围的替代建议。
