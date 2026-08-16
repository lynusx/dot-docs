---
title: buildTextSpanWithSpellCheckSuggestions
slug: buildTextSpanWithSpellCheckSuggestions-function
---

```dart
TextSpan buildTextSpanWithSpellCheckSuggestions(
  TextEditingValue value,
  bool composingWithinCurrentTextRange,
  TextStyle? style,
  TextStyle misspelledTextStyle,
  SpellCheckResults spellCheckResults,
)
```

根据文本输入的当前状态和拼写检查结果构建 [TextSpan] 树。

[value] 是文本输入组件请求渲染的当前 [TextEditingValue]。[composingWithinCurrentTextRange] 表示 [value] 中是否存在有效的组字范围。[style] 是用于渲染 [value] 文本的 [TextStyle]，[misspelledTextStyle] 是用于渲染 [value] 文本中拼写错误单词的 [TextStyle]。[spellCheckResults] 是对 [value] 文本进行拼写检查所得的结果。
