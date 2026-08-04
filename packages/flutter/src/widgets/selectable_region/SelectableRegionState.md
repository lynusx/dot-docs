---
title: SelectableRegionState
slug: SelectableRegionState-class
---

State for a [SelectableRegion].

## 实例属性

### contextMenuAnchors
no setter
{@macro flutter.widgets.EditableText.getAnchors}

See also:

- [contextMenuButtonItems], which provides the [ContextMenuButtonItem]s for the default context menu buttons.

### contextMenuButtonItems
no setter
Returns the [ContextMenuButtonItem]s representing the buttons in this platform's default selection menu.

See also:

- [SelectableRegion.getSelectableButtonItems], which performs a similar role, but for any selectable text, not just specifically SelectableRegion.
- [EditableTextState.contextMenuButtonItems], which performs a similar role but for content that is not just selectable but also editable.
- [contextMenuAnchors], which provides the anchor points for the default context menu.
- [AdaptiveTextSelectionToolbar], which builds the toolbar itself, and can take a list of [ContextMenuButtonItem]s with [AdaptiveTextSelectionToolbar.buttonItems].
- [AdaptiveTextSelectionToolbar.getAdaptiveButtons], which builds the button Widgets for the current platform given [ContextMenuButtonItem]s.

### endGlyphHeight
no setter
The line height at the end of the current selection.

### selectionEndpoints
no setter
Returns the local coordinates of the endpoints of the current selection.

### selectionOverlay
no setter
The [SelectionOverlay] that is currently visible on the screen.

Can be null if there is no visible [SelectionOverlay].

### startGlyphHeight
no setter
The line height at the start of the current selection.

## 实例方法

### clearSelection

```dart
void clearSelection()
```

Removes the ongoing selection for this [SelectableRegion].

