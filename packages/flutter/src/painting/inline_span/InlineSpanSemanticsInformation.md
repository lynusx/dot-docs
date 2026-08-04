---
title: InlineSpanSemanticsInformation
slug: InlineSpanSemanticsInformation-class
---

The textual and semantic label information for an [InlineSpan].

For [PlaceholderSpan]s, [InlineSpanSemanticsInformation.placeholder] is used by default.

See also:

- [InlineSpan.getSemanticsInformation]

## 构造函数

### new

```dart
const InlineSpanSemanticsInformation(
  String text, {
  bool isPlaceholder = false,
  String? semanticsLabel,
  String? semanticsIdentifier,
  List<ui.StringAttribute> stringAttributes = const <ui.StringAttribute>[],
  GestureRecognizer? recognizer,
})
```

Constructs an object that holds the text and semantics label values of an [InlineSpan].

Use [InlineSpanSemanticsInformation.placeholder] instead of directly setting [isPlaceholder].

## 静态属性

### placeholder
The text info for a [PlaceholderSpan].

## 实例属性

### isPlaceholder
Whether this is for a placeholder span.

### recognizer
The gesture recognizer, if any, for this span.

### requiresOwnNode
True if this configuration should get its own semantics node.

This will be the case if the [recognizer] is not null, or if [isPlaceholder] is true, or if [semanticsIdentifier] has a value.

### semanticsIdentifier
The semanticsIdentifier, if any.

### semanticsLabel
The semanticsLabel, if any.

### stringAttributes
The string attributes attached to this semantics information

### text
The text value, if any. For [PlaceholderSpan]s, this will be the unicode placeholder value.

