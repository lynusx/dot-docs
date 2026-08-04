---
title: StringAttribute
slug: StringAttribute-class
---

An abstract interface for string attributes that affects how assistive technologies, e.g. VoiceOver or TalkBack, treat the text.

See also:

- [AttributedString], where the string attributes are used.
- [SpellOutStringAttribute], which causes the assistive technologies to spell out the string character by character when announcing the string.
- [LocaleStringAttribute], which causes the assistive technologies to treat the string in the specific language.

## 实例属性

### range
The range of the text to which this attribute applies.

## 实例方法

### copy

```dart
StringAttribute copy({required TextRange range})
```

Creates a new attribute with all properties copied except for range, which is updated to the specified value.

For example, the [LocaleStringAttribute] specifies a [Locale] for its range of characters. Copying it will result in a new [LocaleStringAttribute] that has the same locale but an updated [TextRange].

