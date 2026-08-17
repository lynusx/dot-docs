---
title: TextLayoutMetrics
slug: TextLayoutMetrics-class
---

用于访问实现该接口的文本的可视信息的一个只读接口。

## 静态方法

### isLineTerminator

```dart
bool isLineTerminator(int codeUnit)
```

检查给定的码元（code unit）是否为行终止符字符。

包括来自 ASCII 的换行符 (https://www.unicode.org/standard/reports/tr13/tr13-5.html)。

### isWhitespace

```dart
bool isWhitespace(int codeUnit)
```

检查给定的码元（code unit）是否为空白符或分隔符字符。

包括来自 ASCII 的换行符，以及来自 [Unicode 分隔符类别](https://www.compart.com/en/unicode/category/Zs) 的分隔符。

## 实例方法

### getLineAtOffset

```dart
TextSelection getLineAtOffset(TextPosition position)
```

{@template flutter.services.TextLayoutMetrics.getLineAtOffset}
返回一个 [TextSelection]，其中包含给定 [TextPosition] 所在的行。
{@endtemplate}

### getTextPositionAbove

```dart
TextPosition getTextPositionAbove(TextPosition position)
```

{@template flutter.services.TextLayoutMetrics.getTextPositionAbove}
返回文本中给定偏移量上方一行的 TextPosition。

如果该偏移量已经在第一行，则返回给定的偏移量本身。
{@endtemplate}

### getTextPositionBelow

```dart
TextPosition getTextPositionBelow(TextPosition position)
```

{@template flutter.services.TextLayoutMetrics.getTextPositionBelow}
返回文本中给定偏移量下方一行的 TextPosition。

如果该偏移量已经在最后一行，则返回给定的偏移量本身。
{@endtemplate}

### getWordBoundary

```dart
TextRange getWordBoundary(TextPosition position)
```

{@macro flutter.painting.TextPainter.getWordBoundary}

