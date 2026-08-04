---
title: LocaleStringAttribute
slug: LocaleStringAttribute-class
---

A string attribute that causes the assistive technologies, e.g. VoiceOver, to treat string as a certain language.

See also:

- [AttributedString], where the string attributes are used.
- [SpellOutStringAttribute], which causes the assistive technologies to spell out the string character by character when announcing the string.

## 构造函数

### new

```dart
LocaleStringAttribute({required TextRange range, required Locale locale})
```

Creates a string attribute that denotes the text in [range] must be treated as the language specified by the [locale] when the assistive technologies announce the string.

## 实例属性

### locale
The language of this attribute.

