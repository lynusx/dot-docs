---
title: SelectionResult
slug: SelectionResult-enum
---

The result after handling a [SelectionEvent].

[SelectionEvent]s are sent from [SelectionRegistrar] to be handled by [SelectionHandler.dispatchSelectionEvent]. The subclasses of [SelectionHandler] or [Selectable] must return appropriate [SelectionResult]s after handling the events.

This is used by the [SelectionContainer] to determine how a selection expands across its [Selectable] children.

## 枚举值

### next
There is nothing left to select forward in this [Selectable], and further selection should extend to the next [Selectable] in screen order.

{@template flutter.rendering.selection.SelectionResult.footNote}
This is used after subclasses [SelectionHandler] or [Selectable] handled [SelectionEdgeUpdateEvent].
{@endtemplate}

### previous
Selection does not reach this [Selectable] and is located before it in screen order.

{@macro flutter.rendering.selection.SelectionResult.footNote}

### end
Selection ends in this [Selectable].

Part of the [Selectable] may or may not be selected, but there is still content to select forward or backward.

{@macro flutter.rendering.selection.SelectionResult.footNote}

### pending
The result can't be determined in this frame.

This is typically used when the subtree is scrolling to reveal more content.

{@macro flutter.rendering.selection.SelectionResult.footNote}

### none
There is no result for the selection event.

This is used when a selection result is not applicable, e.g. [SelectAllSelectionEvent], [ClearSelectionEvent], and [SelectWordSelectionEvent].

