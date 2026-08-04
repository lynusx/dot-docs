---
title: PlaceholderSpan
slug: PlaceholderSpan-class
---

An immutable placeholder that is embedded inline within text.

[PlaceholderSpan] represents a placeholder that acts as a stand-in for other content. A [PlaceholderSpan] by itself does not contain useful information to change a [TextSpan]. [WidgetSpan] from the widgets library extends [PlaceholderSpan] and may be used instead to specify a widget as the contents of the placeholder.

Flutter widgets such as [TextField], [Text] and [RichText] do not recognize [PlaceholderSpan] subclasses other than [WidgetSpan]. **Consider implementing the [WidgetSpan] interface instead of the [Placeholder] interface.**


See also:

- [WidgetSpan], a leaf node that represents an embedded inline widget.
- [TextSpan], a node that represents text in a [TextSpan] tree.
- [Text], a widget for showing uniformly-styled text.
- [RichText], a widget for finer control of text rendering.
- [TextPainter], a class for painting [TextSpan] objects on a [Canvas].

## 构造函数

### new

```dart
const PlaceholderSpan({
  ui.PlaceholderAlignment alignment = ui.PlaceholderAlignment.bottom,
  TextBaseline? baseline,
  TextStyle? style,
})
```

Creates a [PlaceholderSpan] with the given values.

A [TextStyle] may be provided with the [style] property, but only the decoration, foreground, background, and spacing options will be used.

## 静态属性

### placeholderCodeUnit
The unicode character to represent a placeholder.

## 实例属性

### alignment
How the placeholder aligns vertically with the text.

See [ui.PlaceholderAlignment] for details on each mode.

### baseline
The [TextBaseline] to align against when using [ui.PlaceholderAlignment.baseline], [ui.PlaceholderAlignment.aboveBaseline], and [ui.PlaceholderAlignment.belowBaseline].

This is ignored when using other alignment modes.

## 实例方法

### computeToPlainText

```dart
void computeToPlainText(
  StringBuffer buffer, {
  bool includeSemanticsLabels = true,
  bool includePlaceholders = true,
})
```

override
[PlaceholderSpan]s are flattened to a `0xFFFC` object replacement character in the plain text representation when `includePlaceholders` is true.

