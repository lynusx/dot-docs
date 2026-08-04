---
title: RenderParagraph
slug: RenderParagraph-class
---

A render object that displays a paragraph of text.

## 构造函数

### new

```dart
RenderParagraph(
  InlineSpan text, {
  TextAlign textAlign = TextAlign.start,
  required TextDirection textDirection,
  bool softWrap = true,
  TextOverflow overflow = TextOverflow.clip,
  @Deprecated(
    'Use textScaler instead. '
    'Use of textScaleFactor was deprecated in preparation for the upcoming nonlinear text scaling support. '
    'This feature was deprecated after v3.12.0-2.0.pre.',
  )
  double textScaleFactor = 1.0,
  TextScaler textScaler = const _UnspecifiedTextScaler(),
  int? maxLines,
  Locale? locale,
  StrutStyle? strutStyle,
  TextWidthBasis textWidthBasis = TextWidthBasis.parent,
  ui.TextHeightBehavior? textHeightBehavior,
  List<RenderBox>? children,
  Color? selectionColor,
  SelectionRegistrar? registrar,
  double devicePixelRatio = 1.0,
})
```

Creates a paragraph render object.

The [maxLines] property may be null (and indeed defaults to null), but if it is not null, it must be greater than zero.

## 实例属性

### debugHasOverflowShader
no setter
Whether this paragraph currently has a [dart:ui.Shader] for its overflow effect.

Used to test this object. Not for use in production.

### devicePixelRatio
no setter
The number of device pixels for each logical pixel.

This is used by some renderers (like WebParagraph on the web) to regenerate the text bitmap when the scale changes.

### didExceedMaxLines
no setter
Whether the text was truncated or ellipsized as laid out.

This returns the [TextPainter.didExceedMaxLines] of the underlying [TextPainter].

Valid only after [layout].

### locale
no setter
Used by this paragraph's internal [TextPainter] to select a locale-specific font.

In some cases, the same Unicode character may be rendered differently depending on the locale. For example, the '骨' character is rendered differently in the Chinese and Japanese locales. In these cases, the [locale] may be used to select a locale-specific font.

### locale
The value may be null.

### maxLines
no setter
An optional maximum number of lines for the text to span, wrapping if necessary. If the text exceeds the given number of lines, it will be truncated according to [overflow] and [softWrap].

### maxLines
The value may be null. If it is not null, then it must be greater than zero.

### overflow
no setter
How visual overflow should be handled.

### preferredLineHeight
no setter
An estimate of the height of a line in the text. See [TextPainter.preferredLineHeight].

This does not require the layout to be updated.

### registrar
no setter
The [SelectionRegistrar] this paragraph will be, or is, registered to.

### selectionColor
no setter
The color to use when painting the selection.

Ignored if the text is not selectable (e.g. if [registrar] is null).

### selections
no setter
The ongoing selections in this paragraph.

The selection does not include selections in [PlaceholderSpan] if there are any.

### softWrap
no setter
Whether the text should break at soft line breaks.

If false, the glyphs in the text will be positioned as if there was unlimited horizontal space.

If [softWrap] is false, [overflow] and [textAlign] may have unexpected effects.

### strutStyle
no setter
{@macro flutter.painting.textPainter.strutStyle}

### strutStyle
The value may be null.

### text
no setter
The text to display.

### textAlign
no setter
How the text should be aligned horizontally.

### textDirection
no setter
The directionality of the text.

This decides how the [TextAlign.start], [TextAlign.end], and [TextAlign.justify] values of [textAlign] are interpreted.

This is also used to disambiguate how to render bidirectional text. For example, if the [text] is an English phrase followed by a Hebrew phrase, in a [TextDirection.ltr] context the English phrase will be on the left and the Hebrew phrase to its right, while in a [TextDirection.rtl] context, the English phrase will be on the right and the Hebrew phrase on its left.

### textHeightBehavior
no setter
{@macro dart.ui.textHeightBehavior}

### textScaleFactor
no setter
Deprecated. Will be removed in a future version of Flutter. Use [textScaler] instead.

The number of font pixels for each logical pixel.

For example, if the text scale factor is 1.5, text will be 50% larger than the specified font size.

### textScaler
no setter
{@macro flutter.painting.textPainter.textScaler}

### textSize
no setter
Returns the size of the text as laid out.

This can differ from [size] if the text overflowed or if the [constraints] provided by the parent [RenderObject] forced the layout to be bigger than necessary for the given [text].

This returns the [TextPainter.size] of the underlying [TextPainter].

Valid only after [layout].

### textWidthBasis
no setter
{@macro flutter.painting.textPainter.textWidthBasis}

## 实例方法

### getBoxesForSelection

```dart
List<ui.TextBox> getBoxesForSelection(
  TextSelection selection, {
  ui.BoxHeightStyle boxHeightStyle = ui.BoxHeightStyle.tight,
  ui.BoxWidthStyle boxWidthStyle = ui.BoxWidthStyle.tight,
})
```

Returns a list of rects that bound the given selection.

The [boxHeightStyle] and [boxWidthStyle] arguments may be used to select the shape of the [TextBox]es. These properties default to [ui.BoxHeightStyle.tight] and [ui.BoxWidthStyle.tight] respectively.

A given selection might have more than one rect if the [RenderParagraph] contains multiple [InlineSpan]s or bidirectional text, because logically contiguous text might not be visually contiguous.

Valid only after [layout].

See also:

- [TextPainter.getBoxesForSelection], the method in TextPainter to get the equivalent boxes.

### getFullHeightForCaret

```dart
double getFullHeightForCaret(TextPosition position)
```

{@macro flutter.painting.textPainter.getFullHeightForCaret}

Valid only after [layout].

### getOffsetForCaret

```dart
Offset getOffsetForCaret(TextPosition position, Rect caretPrototype)
```

Returns the offset at which to paint the caret.

Valid only after [layout].

### getPositionForOffset

```dart
TextPosition getPositionForOffset(Offset offset)
```

Returns the position within the text for the given pixel offset.

Valid only after [layout].

### getWordBoundary

```dart
TextRange getWordBoundary(TextPosition position)
```

Returns the text range of the word at the given offset. Characters not part of a word, such as spaces, symbols, and punctuation, have word breaks on both sides. In such cases, this method will return a text range that contains the given text position.

Word boundaries are defined more precisely in Unicode Standard Annex #29 <http://www.unicode.org/reports/tr29/#Word_Boundaries>.

Valid only after [layout].

### selectableBelongsToParagraph

```dart
bool selectableBelongsToParagraph(Selectable selectable)
```

Determines whether the given [Selectable] was created by this [RenderParagraph].

The [RenderParagraph] splits its text into multiple [Selectable]s, delimited by [PlaceholderSpan]s or [WidgetSpan]s.

