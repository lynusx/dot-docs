---
title: StringAttribute
slug: StringAttribute-class
---

用于影响辅助技术（例如 VoiceOver 或 TalkBack）如何处理文本的字符串属性的抽象接口。

另请参阅：

- [AttributedString]，字符串属性的使用场景。
- [SpellOutStringAttribute]，使辅助技术在朗读字符串时逐字母拼读。
- [LocaleStringAttribute]，使辅助技术按特定语言处理字符串。

## 实例属性

### range

此属性所应用的文本范围。

## 实例方法

### copy

```dart
StringAttribute copy({required TextRange range})
```

创建一个新属性，复制所有属性，但 range 会更新为指定的值。

例如，[LocaleStringAttribute] 为其字符范围指定了一个 [Locale]。复制它会得到一个新的 [LocaleStringAttribute]，该对象的 locale 相同，但 [TextRange] 会更新。
