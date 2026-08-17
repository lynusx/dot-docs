---
title: LocaleStringAttribute
slug: LocaleStringAttribute-class
---

一种字符串属性，使辅助技术（例如 VoiceOver）将字符串按特定语言处理。

另请参阅：

- [AttributedString]，字符串属性的使用场景。
- [SpellOutStringAttribute]，使辅助技术在朗读字符串时逐字母拼读。

## 构造函数

### new

```dart
LocaleStringAttribute({required TextRange range, required Locale locale})
```

创建一个字符串属性，表示辅助技术在朗读该字符串时，必须将 [range] 范围内的文本按 [locale] 指定的语言处理。

## 实例属性

### locale

此属性的语言。
