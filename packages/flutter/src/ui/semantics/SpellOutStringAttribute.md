---
title: SpellOutStringAttribute
slug: SpellOutStringAttribute-class
---

A string attribute that causes the assistive technologies, e.g. VoiceOver, to spell out the string character by character.

See also:

- [AttributedString], where the string attributes are used.
- [LocaleStringAttribute], which causes the assistive technologies to treat the string in the specific language.

## 构造函数

### new

```dart
SpellOutStringAttribute({required TextRange range})
```

Creates a string attribute that denotes the text in [range] must be spell out when the assistive technologies announce the string.

