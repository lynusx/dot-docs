---
title: PlaceholderSpanIndexSemanticsTag
slug: PlaceholderSpanIndexSemanticsTag-class
---

由 [RenderParagraph] 使用，用于将其渲染子级映射到对应的语义节点。

[RichText] 使用它来标记其占位符 span 与其语义节点之间的关联。

## 构造函数

### new

```dart
const PlaceholderSpanIndexSemanticsTag(int index)
```

使用给定的 `index` 创建一个语义标签。

`index` 相同的不同 [PlaceholderSpanIndexSemanticsTag] 会被视为相同。

## 实例属性

### index

此标签的索引。
