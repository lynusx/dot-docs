---
title: DefaultTextStyle
slug: DefaultTextStyle-class
---

The text style to apply to descendant [Text] widgets which don't have an explicit style.

A [MediaQuery] ancestor of a [Text] widget may still override the [TextStyle.height], [TextStyle.letterSpacing], and [TextStyle.wordSpacing] of the [TextStyle] set by this [DefaultTextStyle] widget through its [MediaQueryData.lineHeightScaleFactorOverride], [MediaQueryData.letterSpacingOverride], and [MediaQueryData.wordSpacingOverride] members.

{@tool dartpad}
This example shows how to use [DefaultTextStyle.merge] to create a default text style that inherits styling information from the current default text style and overrides some properties.

** See code in examples/api/lib/widgets/text/text.0.dart **
{@end-tool}

See also:

- [AnimatedDefaultTextStyle], which animates changes in the text style smoothly over a given duration.
- [DefaultTextStyleTransition], which takes a provided [Animation] to animate changes in text style smoothly over time.

## 构造函数

### new

```dart
const DefaultTextStyle({
  Key? key,
  required TextStyle style,
  TextAlign? textAlign,
  bool softWrap = true,
  TextOverflow overflow = TextOverflow.clip,
  int? maxLines,
  TextWidthBasis textWidthBasis = TextWidthBasis.parent,
  ui.TextHeightBehavior? textHeightBehavior,
  required Widget child,
})
```

Creates a default text style for the given subtree.

Consider using [DefaultTextStyle.merge] to inherit styling information from the current default text style for a given [BuildContext].

The [maxLines] property may be null (and indeed defaults to null), but if it is not null, it must be greater than zero.

### fallback

```dart
const DefaultTextStyle.fallback({Key? key})
```

A const-constructable default text style that provides fallback values.

Returned from [of] when the given [BuildContext] doesn't have an enclosing default text style.

This constructor creates a [DefaultTextStyle] with an invalid [child], which means the constructed value cannot be incorporated into the tree.

## 静态方法

### merge

```dart
Widget merge({
  Key? key,
  TextStyle? style,
  TextAlign? textAlign,
  bool? softWrap,
  TextOverflow? overflow,
  int? maxLines,
  TextWidthBasis? textWidthBasis,
  TextHeightBehavior? textHeightBehavior,
  required Widget child,
})
```

Creates a default text style that overrides the text styles in scope at this point in the widget tree.

The given [style] is merged with the [style] from the default text style for the [BuildContext] where the widget is inserted, and any of the other arguments that are not null replace the corresponding properties on that same default text style.

This constructor cannot be used to override the [maxLines] property of the ancestor with the value null, since null here is used to mean "defer to ancestor". To replace a non-null [maxLines] from an ancestor with the null value (to remove the restriction on number of lines), manually obtain the ambient [DefaultTextStyle] using [DefaultTextStyle.of], then create a new [DefaultTextStyle] using the [DefaultTextStyle.new] constructor directly. See the source below for an example of how to do this (since that's essentially what this constructor does).

If a [textHeightBehavior] is provided, the existing configuration will be replaced completely. To retain part of the original [textHeightBehavior], manually obtain the ambient [DefaultTextStyle] using [DefaultTextStyle.of].

### of

```dart
DefaultTextStyle of(BuildContext context)
```

The closest instance of this class that encloses the given context.

If no such instance exists, returns an instance created by [DefaultTextStyle.fallback], which contains fallback values.

Typical usage is as follows:

```dart
DefaultTextStyle style = DefaultTextStyle.of(context);
```

## 实例属性

### maxLines
An optional maximum number of lines for the text to span, wrapping if necessary. If the text exceeds the given number of lines, it will be truncated according to [overflow].

If this is 1, text will not wrap. Otherwise, text will be wrapped at the edge of the box.

If this is non-null, it will override even explicit null values of [Text.maxLines].

### overflow
How visual overflow should be handled.

If [softWrap] is true or null, the glyph causing overflow, and those that follow, will not be rendered. Otherwise, it will be shown with the given overflow option.

### softWrap
Whether the text should break at soft line breaks.

If false, the glyphs in the text will be positioned as if there was unlimited horizontal space.

This also decides the [overflow] property's behavior. If this is true or null, the glyph causing overflow, and those that follow, will not be rendered.

### style
The text style to apply.

### textAlign
How each line of text in the Text widget should be aligned horizontally.

### textHeightBehavior
{@macro dart.ui.textHeightBehavior}

### textWidthBasis
The strategy to use when calculating the width of the Text.

See [TextWidthBasis] for possible values and their implications.

