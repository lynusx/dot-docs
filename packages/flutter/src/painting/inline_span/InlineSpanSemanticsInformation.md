---
title: InlineSpanSemanticsInformation
slug: InlineSpanSemanticsInformation-class
---

[InlineSpan] 的文本与语义标签信息。

对于 [PlaceholderSpan]，默认使用 [InlineSpanSemanticsInformation.placeholder]。

另请参阅：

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

构造一个对象，保存 [InlineSpan] 的文本和语义标签的值。

请使用 [InlineSpanSemanticsInformation.placeholder]，而不要直接设置 [isPlaceholder]。

## 静态属性

### placeholder

[PlaceholderSpan] 的文本信息。

## 实例属性

### isPlaceholder

此对象是否用于占位符 span。

### recognizer

此 span 的手势识别器（如果有）。

### requiresOwnNode

如果此配置应拥有自己的语义节点，则为 true。

如果 [recognizer] 不为 null，或者 [isPlaceholder] 为 true，或者 [semanticsIdentifier] 有值，就属于这种情况。

### semanticsIdentifier

语义标识符（semanticsIdentifier），如果有。

### semanticsLabel

语义标签（semanticsLabel），如果有。

### stringAttributes

附加到此语义信息上的字符串属性。

### text

文本值（如果有）。对于 [PlaceholderSpan]，此值将是 Unicode 占位符值。
