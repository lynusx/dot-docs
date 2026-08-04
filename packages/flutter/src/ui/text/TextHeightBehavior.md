---
title: TextHeightBehavior
slug: TextHeightBehavior-class
---

{@template dart.ui.textHeightBehavior}
Defines how to apply [TextStyle.height] over and under text.

[TextHeightBehavior.applyHeightToFirstAscent] and [TextHeightBehavior.applyHeightToLastDescent] represent whether the [TextStyle.height] modifier will be applied to the corresponding metric. By default both properties are true, and [TextStyle.height] is applied as normal. When set to false, the font's default ascent will be used.

[TextHeightBehavior.leadingDistribution] determines how the leading is distributed over and under text. This property applies before [TextHeightBehavior.applyHeightToFirstAscent] and [TextHeightBehavior.applyHeightToLastDescent].

{@endtemplate}

## 构造函数

### new

```dart
const TextHeightBehavior({
  bool applyHeightToFirstAscent = true,
  bool applyHeightToLastDescent = true,
  TextLeadingDistribution leadingDistribution =
      TextLeadingDistribution.proportional,
})
```

Creates a new TextHeightBehavior object.

- applyHeightToFirstAscent: When true, the [TextStyle.height] modifier will be applied to the ascent of the first line. When false, the font's default ascent will be used.
- applyHeightToLastDescent: When true, the [TextStyle.height] modifier will be applied to the descent of the last line. When false, the font's default descent will be used.
- leadingDistribution: How the leading is distributed over and under text.

All properties default to true (height modifications applied as normal).

### _fromEncoded

```dart
const TextHeightBehavior._fromEncoded(
  int encoded,
  TextLeadingDistribution leadingDistribution,
)
```

Creates a new TextHeightBehavior object from an encoded form.

See [_encode] for the creation of the encoded form.

## 实例属性

### applyHeightToFirstAscent
Whether to apply the [TextStyle.height] modifier to the ascent of the first line in the paragraph.

When true, the [TextStyle.height] modifier will be applied to the ascent of the first line. When false, the font's default ascent will be used and the [TextStyle.height] will have no effect on the ascent of the first line.

This property only has effect if a non-null [TextStyle.height] is specified.

Defaults to true (height modifications applied as normal).

### applyHeightToLastDescent
Whether to apply the [TextStyle.height] modifier to the descent of the last line in the paragraph.

When true, the [TextStyle.height] modifier will be applied to the descent of the last line. When false, the font's default descent will be used and the [TextStyle.height] will have no effect on the descent of the last line.

This property only has effect if a non-null [TextStyle.height] is specified.

Defaults to true (height modifications applied as normal).

### leadingDistribution
{@template dart.ui.textLeadingDistribution}
How the ["leading"](https://en.wikipedia.org/wiki/Leading) is distributed over and under the text.

Does not affect layout when [TextStyle.height] is not specified. The leading can become negative, for example, when [TextLeadingDistribution.even] is used with a [TextStyle.height] much smaller than 1.0.
{@endtemplate}

Defaults to [TextLeadingDistribution.proportional],

