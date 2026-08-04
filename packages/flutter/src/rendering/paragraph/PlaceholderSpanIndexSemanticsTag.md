---
title: PlaceholderSpanIndexSemanticsTag
slug: PlaceholderSpanIndexSemanticsTag-class
---

Used by the [RenderParagraph] to map its rendering children to their corresponding semantics nodes.

The [RichText] uses this to tag the relation between its placeholder spans and their semantics nodes.

## 构造函数

### new

```dart
const PlaceholderSpanIndexSemanticsTag(int index)
```

Creates a semantics tag with the input `index`.

Different [PlaceholderSpanIndexSemanticsTag]s with the same `index` are consider the same.

## 实例属性

### index
The index of this tag.

