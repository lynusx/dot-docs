---
title: TextGranularity
slug: TextGranularity-enum
---

选择控点在文本中移动的单位。

[GranularlyExtendSelectionEvent] 使用此枚举描述 [Selectable] 应如何扩展其选区。

## 枚举值

### character

移动选择控点时，将每个字符视为一个原子单位。

### word

移动选择控点时，将单词视为一个原子单位。

### paragraph

移动选择控点时，将一个段落视为一个原子单位。

### line

移动选择控点时，将每个换行视为一个原子单位。

### document

移动选择控点时，将整个文档视为一个原子单位。
