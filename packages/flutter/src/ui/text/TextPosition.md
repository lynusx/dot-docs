---
title: TextPosition
slug: TextPosition-class
---

文本字符串中的一个位置。

TextPosition 可用于描述字符之间的一个光标位置。[offset] 指向该字符串中第 `offset - 1` 个字符与第 `offset` 个字符之间的位置，[affinity] 用于描述该位置归属于哪个字符。

一种使用场景是渲染文本被强制换行时：此时换行发生处的偏移量，在视觉上既可能出现在第一行的末尾，也可能出现在第二行的开头。另一种场景是双向文本：处于两种不同文本方向交界处的偏移量，在渲染文本中可能对应两个位置之一。

关于 TextAffinity 如何消除此类情形的歧义，更多信息参阅 [TextAffinity] 的文档。

## 构造函数

### new

```dart
const TextPosition({
  required int offset,
  TextAffinity affinity = TextAffinity.downstream,
})
```

创建一个表示字符串中特定位置的对象。

参数不能为空（因此 [offset] 参数是必需的）。

## 实例属性

### affinity

用于消除歧义：[offset] 给出的字符串位置，可能对应渲染文本中两个不同的视觉位置。例如，当文本被强制换行，或一段文本字符串以多种文本方向渲染时，就可能出现这种情况。

关于 TextAffinity 如何消除此类情形的歧义，更多信息参阅 [TextAffinity] 的文档。

### offset

文本字符串表示中，紧跟在该位置之后的字符的索引。

例如，给定字符串 `'Hello'`，偏移量 0 表示光标位于 `H` 之前，偏移量 5 表示光标恰好位于 `o` 之后。
