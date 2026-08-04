---
title: TextStyle
slug: TextStyle-class
---

An opaque object that determines the size, position, and rendering of text.

See also:

- [TextStyle](https://api.flutter.dev/flutter/painting/TextStyle-class.html), the class in the [painting] library.

## 构造函数

### new

```dart
TextStyle({
  Color? color,
  TextDecoration? decoration,
  Color? decorationColor,
  TextDecorationStyle? decorationStyle,
  double? decorationThickness,
  FontWeight? fontWeight,
  FontStyle? fontStyle,
  TextBaseline? textBaseline,
  String? fontFamily,
  List<String>? fontFamilyFallback,
  double? fontSize,
  double? letterSpacing,
  double? wordSpacing,
  double? height,
  TextLeadingDistribution? leadingDistribution,
  Locale? locale,
  Paint? background,
  Paint? foreground,
  List<Shadow>? shadows,
  List<FontFeature>? fontFeatures,
  List<FontVariation>? fontVariations,
})
```

Creates a new TextStyle object.

- `color`: The color to use when painting the text. If this is specified, `foreground` must be null.
- `decoration`: The decorations to paint near the text (e.g., an underline).
- `decorationColor`: The color in which to paint the text decorations.
- `decorationStyle`: The style in which to paint the text decorations (e.g., dashed).
- `decorationThickness`: The thickness of the decoration as a multiplier on the thickness specified by the font.
- `fontWeight`: The typeface thickness to use when painting the text (e.g., bold).
- `fontStyle`: The typeface variant to use when drawing the letters (e.g., italics).
- `fontFamily`: The name of the font to use when painting the text (e.g., Roboto). If a `fontFamilyFallback` is provided and `fontFamily` is not, then the first font family in `fontFamilyFallback` will take the position of the preferred font family. When a higher priority font cannot be found or does not contain a glyph, a lower priority font will be used.
- `fontFamilyFallback`: An ordered list of the names of the fonts to fallback on when a glyph cannot be found in a higher priority font. When the `fontFamily` is null, the first font family in this list is used as the preferred font. Internally, the 'fontFamily` is concatenated to the front of this list. When no font family is provided through 'fontFamilyFallback' (null or empty) or `fontFamily`, then the platform default font will be used.
- `fontSize`: The size of glyphs (in logical pixels) to use when painting the text.
- `letterSpacing`: The amount of space (in logical pixels) to add between each letter.
- `wordSpacing`: The amount of space (in logical pixels) to add at each sequence of white-space (i.e. between each word).
- `textBaseline`: The common baseline that should be aligned between this text span and its parent text span, or, for the root text spans, with the line box.
- `height`: The height of this text span, as a multiplier of the font size. Setting the `height` to `kTextHeightNone` will allow the line height to take the height as defined by the font, which may not be exactly the height of the fontSize.
- `leadingDistribution`: When `height` is set to a non-null that is not `kTextHeightNone`, how the extra vertical space should be distributed over and under the text. Defaults to the paragraph's [TextHeightBehavior] if left unspecified.
- `locale`: The locale used to select region-specific glyphs.
- `background`: The paint drawn as a background for the text.
- `foreground`: The paint used to draw the text. If this is specified, `color` must be null.
- `fontFeatures`: The font features that should be applied to the text.
- `fontVariations`: The font variations that should be applied to the text.

