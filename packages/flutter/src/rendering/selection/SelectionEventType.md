---
title: SelectionEventType
slug: SelectionEventType-enum
---

The type of a [SelectionEvent].

Used by [SelectionEvent.type] to distinguish different types of events.

## 枚举值

### startEdgeUpdate
An event to update the selection start edge.

Used by [SelectionEdgeUpdateEvent].

### endEdgeUpdate
An event to update the selection end edge.

Used by [SelectionEdgeUpdateEvent].

### clear
An event to clear the current selection.

Used by [ClearSelectionEvent].

### selectAll
An event to select all the available content.

Used by [SelectAllSelectionEvent].

### selectWord
An event to select a word at the location [SelectWordSelectionEvent.globalPosition].

Used by [SelectWordSelectionEvent].

### selectParagraph
An event to select a paragraph at the location [SelectParagraphSelectionEvent.globalPosition].

Used by [SelectParagraphSelectionEvent].

### granularlyExtendSelection
An event that extends the selection by a specific [TextGranularity].

### directionallyExtendSelection
An event that extends the selection in a specific direction.

