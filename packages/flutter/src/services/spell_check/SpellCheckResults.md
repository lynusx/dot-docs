---
title: SpellCheckResults
slug: SpellCheckResults-class
---

一种数据结构，将拼写检查器返回结果中的 [SuggestionSpan] 与相关文本组合在一起。

## 构造函数

### new

```dart
const SpellCheckResults(
  String spellCheckedText,
  List<SuggestionSpan> suggestionSpans,
)
```

基于对某段文本输入进行拼写检查所收到的结果创建 results。

## 实例属性

### spellCheckedText

[suggestionSpans] 所对应的文本。

### suggestionSpans

[spellCheckedText] 的拼写检查结果。

另请参阅：

- [SuggestionSpan]，拼写错误文本的范围及对应的替换建议。
