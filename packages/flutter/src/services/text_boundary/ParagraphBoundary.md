---
title: ParagraphBoundary
slug: ParagraphBoundary-class
---

A text boundary that uses paragraphs as logical boundaries.

A paragraph is defined as the range between line terminators. If no line terminators exist then the paragraph boundary is the entire document.

## 构造函数

### new

```dart
const ParagraphBoundary(String _text)
```

Creates a [ParagraphBoundary] with the text.

## 实例方法

### getLeadingTextBoundaryAt

```dart
int? getLeadingTextBoundaryAt(int position)
```

override
Returns the [int] representing the start position of the paragraph that bounds the given `position`. The returned [int] is the position of the code unit that follows the line terminator that encloses the desired paragraph.

### getTrailingTextBoundaryAt

```dart
int? getTrailingTextBoundaryAt(int position)
```

override
Returns the [int] representing the end position of the paragraph that bounds the given `position`. The returned [int] is the position of the code unit representing the trailing line terminator that encloses the desired paragraph.

