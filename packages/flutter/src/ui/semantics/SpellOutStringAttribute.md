---
title: SpellOutStringAttribute
slug: SpellOutStringAttribute-class
---

一种字符串属性，使辅助技术（例如 VoiceOver）在朗读字符串时逐字母拼读。

另请参阅：

- [AttributedString]，字符串属性的使用场景。
- [LocaleStringAttribute]，使辅助技术按特定语言处理字符串。

## 构造函数

### new

```dart
SpellOutStringAttribute({required TextRange range})
```

创建一个字符串属性，表示辅助技术在朗读该字符串时，必须逐字母拼读 [range] 范围内的文本。
