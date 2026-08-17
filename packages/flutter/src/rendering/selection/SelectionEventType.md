---
title: SelectionEventType
slug: SelectionEventType-enum
---

[SelectionEvent] 的类型。

由 [SelectionEvent.type] 用于区分不同类型的事件。

## 枚举值

### startEdgeUpdate

用于更新选区起始边缘的事件。

由 [SelectionEdgeUpdateEvent] 使用。

### endEdgeUpdate

用于更新选区结束边缘的事件。

由 [SelectionEdgeUpdateEvent] 使用。

### clear

用于清除当前选区的事件。

由 [ClearSelectionEvent] 使用。

### selectAll

用于选中所有可用内容的事件。

由 [SelectAllSelectionEvent] 使用。

### selectWord

用于选中 [SelectWordSelectionEvent.globalPosition] 位置处单词的事件。

由 [SelectWordSelectionEvent] 使用。

### selectParagraph

用于选中 [SelectParagraphSelectionEvent.globalPosition] 位置处段落的事件。

由 [SelectParagraphSelectionEvent] 使用。

### granularlyExtendSelection

按指定 [TextGranularity] 扩展选区的事件。

### directionallyExtendSelection

按指定方向扩展选区的事件。
