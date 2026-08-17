---
title: SpellCheckService
slug: SpellCheckService-class
---

决定如何获取文本输入的拼写检查结果。

## 实例方法

### fetchSpellCheckSuggestions

```dart
Future<List<SuggestionSpan>?> fetchSpellCheckSuggestions(
  Locale locale,
  String text,
)
```

发起一次拼写检查请求。

返回一个 [Future]，该 Future 会解析为一个 [List]，其中包含给定 [Locale] 下、给定 [String] 中所有拼写错误单词对应的 [SuggestionSpan]。

如果返回值解析为 null，则表示获取拼写检查建议失败。如果获取建议成功但没有找到任何建议，[Future] 应解析为一个空列表。

