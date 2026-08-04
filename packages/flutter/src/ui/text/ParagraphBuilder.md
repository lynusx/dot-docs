---
title: ParagraphBuilder
slug: ParagraphBuilder-class
---

Builds a [Paragraph] containing text with the given styling information.

To set the paragraph's alignment, truncation, and ellipsizing behavior, pass an appropriately-configured [ParagraphStyle] object to the [ParagraphBuilder.new] constructor.

Then, call combinations of [pushStyle], [addText], and [pop] to add styled text to the object.

Finally, call [build] to obtain the constructed [Paragraph] object. After this point, the builder is no longer usable.

After constructing a [Paragraph], call [Paragraph.layout] on it and then paint it with [Canvas.drawParagraph].

## 构造函数

### new

```dart
ParagraphBuilder(ParagraphStyle style)
```

Creates a new [ParagraphBuilder] object, which is used to create a [Paragraph].

## 实例属性

### placeholderCount
no setter
The number of placeholders currently in the paragraph.

### placeholderScales
no setter
The scales of the placeholders in the paragraph.

## 实例方法

### addPlaceholder

```dart
void addPlaceholder(
  double width,
  double height,
  PlaceholderAlignment alignment, {
  double scale = 1.0,
  double? baselineOffset,
  TextBaseline? baseline,
})
```

Adds an inline placeholder space to the paragraph.

The paragraph will contain a rectangular space with no text of the dimensions specified.

The `width` and `height` parameters specify the size of the placeholder rectangle.

The `alignment` parameter specifies how the placeholder rectangle will be vertically aligned with the surrounding text. When [PlaceholderAlignment.baseline], [PlaceholderAlignment.aboveBaseline], and [PlaceholderAlignment.belowBaseline] alignment modes are used, the baseline needs to be set with the `baseline`. When using [PlaceholderAlignment.baseline], `baselineOffset` indicates the distance of the baseline down from the top of the rectangle. The default `baselineOffset` is the `height`.

Examples:

- For a 30x50 placeholder with the bottom edge aligned with the bottom of the text, use: `addPlaceholder(30, 50, PlaceholderAlignment.bottom);`
- For a 30x50 placeholder that is vertically centered around the text, use: `addPlaceholder(30, 50, PlaceholderAlignment.middle);`.
- For a 30x50 placeholder that sits completely on top of the alphabetic baseline, use: `addPlaceholder(30, 50, PlaceholderAlignment.aboveBaseline, baseline: TextBaseline.alphabetic)`.
- For a 30x50 placeholder with 40 pixels above and 10 pixels below the alphabetic baseline, use: `addPlaceholder(30, 50, PlaceholderAlignment.baseline, baseline: TextBaseline.alphabetic, baselineOffset: 40)`.

Lines are permitted to break around each placeholder.

Decorations will be drawn based on the font defined in the most recently pushed [TextStyle]. The decorations are drawn as if unicode text were present in the placeholder space, and will draw the same regardless of the height and alignment of the placeholder. To hide or manually adjust decorations to fit, a text style with the desired decoration behavior should be pushed before adding a placeholder.

Any decorations drawn through a placeholder will exist on the same canvas/layer as the text. This means any content drawn on top of the space reserved by the placeholder will be drawn over the decoration, possibly obscuring the decoration.

Placeholders are represented by a unicode 0xFFFC "object replacement character" in the text buffer. For each placeholder, one object replacement character is added on to the text buffer.

The `scale` parameter will scale the `width` and `height` by the specified amount, and keep track of the scale. The scales of placeholders added can be accessed through [placeholderScales]. This is primarily used for accessibility scaling.

### addText

```dart
void addText(String text)
```

Adds the given text to the paragraph.

The text will be styled according to the current stack of text styles.

### build

```dart
Paragraph build()
```

Applies the given paragraph style and returns a [Paragraph] containing the added text and associated styling.

After calling this function, the paragraph builder object is invalid and cannot be used further.

### pop

```dart
void pop()
```

Ends the effect of the most recent call to [pushStyle].

Internally, the paragraph builder maintains a stack of text styles. Text added to the paragraph is affected by all the styles in the stack. Calling [pop] removes the topmost style in the stack, leaving the remaining styles in effect.

### pushStyle

```dart
void pushStyle(TextStyle style)
```

Applies the given style to the added text until [pop] is called.

See [pop] for details.

