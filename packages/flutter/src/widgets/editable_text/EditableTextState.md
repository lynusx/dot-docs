---
title: EditableTextState
slug: EditableTextState-class
---

State for an [EditableText].

## 实例属性

### clipboardStatus
Detects whether the clipboard can paste.

### contextMenuAnchors
no setter
{@template flutter.widgets.EditableText.getAnchors}
Returns the anchor points for the default context menu.
{@endtemplate}

See also:

- [contextMenuButtonItems], which provides the [ContextMenuButtonItem]s for the default context menu buttons.

### contextMenuButtonItems
no setter
Returns the [ContextMenuButtonItem]s representing the buttons in this platform's default selection menu for [EditableText].

See also:

- [EditableText.getEditableButtonItems], which performs a similar role, but for any editable field, not just specifically EditableText.
- [SystemContextMenu.getDefaultItems], which performs a similar role, but for the system-rendered context menu.
- [SelectableRegionState.contextMenuButtonItems], which performs a similar role but for content that is selectable but not editable.
- [contextMenuAnchors], which provides the anchor points for the default context menu.
- [AdaptiveTextSelectionToolbar], which builds the toolbar itself, and can take a list of [ContextMenuButtonItem]s with [AdaptiveTextSelectionToolbar.buttonItems].
- [AdaptiveTextSelectionToolbar.getAdaptiveButtons], which builds the button Widgets for the current platform given [ContextMenuButtonItem]s.

### cursorBlinkInterval
no setter
The cursor blink interval (the amount of time the cursor is in the "on" state or the "off" state). A complete cursor blink period is twice this value (half on, half off).

### cursorCurrentlyVisible
no setter
Whether the blinking cursor is actually visible at this precise moment (it's hidden half the time, since it blinks).

### renderEditable
The renderer for this widget's descendant.

This property is typically used to notify the renderer of input gestures when [RenderEditable.ignorePointer] is true.

### selectionOverlay
no setter
The current status of the text selection handles.

### spellCheckConfiguration
no setter
Configuration that determines how spell check will be performed.

If possible, this configuration will contain a default for the [SpellCheckService] if it is not otherwise specified.

See also:
- [DefaultSpellCheckService], the spell check service used by default.

### spellCheckEnabled
no setter
Whether or not spell check is enabled.

Spell check is enabled when a [SpellCheckConfiguration] has been specified for the widget.

### spellCheckResults
The most up-to-date spell check results for text input.

These results will be updated via calls to spell check through a [SpellCheckService] and used by this widget to build the [TextSpan] tree for text input and menus for replacement suggestions of misspelled words.

## 实例方法

### beginBatchEdit

```dart
void beginBatchEdit()
```

Begins a new batch edit, within which new updates made to the text editing value will not be sent to the platform text input plugin.

Batch edits nest. When the outermost batch edit finishes, [endBatchEdit] will attempt to send [currentTextEditingValue] to the text input plugin if it detected a change.

### buildTextSpan

```dart
TextSpan buildTextSpan()
```

Builds [TextSpan] from current editing value.

By default makes text in composing range appear as underlined. Descendants can override this method to customize appearance of text.

### buttonItemsForToolbarOptions

```dart
List<ContextMenuButtonItem>? buttonItemsForToolbarOptions([
  TargetPlatform? targetPlatform,
])
```

Returns the [ContextMenuButtonItem]s for the given [ToolbarOptions].

### copySelection

```dart
void copySelection(SelectionChangedCause cause)
```

override
Copy current selection to [Clipboard].

### cutSelection

```dart
void cutSelection(SelectionChangedCause cause)
```

override
Cut current selection to [Clipboard].

### endBatchEdit

```dart
void endBatchEdit()
```

Ends the current batch edit started by the last call to [beginBatchEdit], and send [currentTextEditingValue] to the text input plugin if needed.

Throws an error in debug mode if this [EditableText] is not in a batch edit.

### findSuggestionSpanAtCursorIndex

```dart
SuggestionSpan? findSuggestionSpanAtCursorIndex(int cursorIndex)
```

Finds specified [SuggestionSpan] that matches the provided index using binary search.

See also:

- [SpellCheckSuggestionsToolbar], the Material style spell check suggestions toolbar that uses this method to render the correct suggestions in the toolbar for a misspelled word.

### getGlyphHeights

```dart
({double startGlyphHeight, double endGlyphHeight}) getGlyphHeights()
```

Gets the line heights at the start and end of the selection for the given [EditableTextState].

See also:

- [TextSelectionToolbarAnchors.getSelectionRect], which depends on this information.

### hideMagnifier

```dart
void hideMagnifier()
```

Hides the magnifier.

### lookUpSelection

```dart
Future<void> lookUpSelection(SelectionChangedCause cause)
```

Look up the current selection, as in the "Look Up" edit menu button on iOS.

Currently this is only implemented for iOS.

Throws an error if the selection is empty or collapsed.

### pasteText

```dart
Future<void> pasteText(SelectionChangedCause cause)
```

override
Paste text from [Clipboard].

### requestKeyboard

```dart
void requestKeyboard()
```

Express interest in interacting with the keyboard.

If this control is already attached to the keyboard, this function will request that the keyboard become visible. Otherwise, this function will ask the focus system that it become focused. If successful in acquiring focus, the control will then attach to the keyboard and request that the keyboard become visible.

### searchWebForSelection

```dart
Future<void> searchWebForSelection(SelectionChangedCause cause)
```

Launch a web search on the current selection, as in the "Search Web" edit menu button on iOS.

Currently this is only implemented for iOS.

When 'obscureText' is true or the selection is empty, this function will not do anything

### selectAll

```dart
void selectAll(SelectionChangedCause cause)
```

override
Select the entire text value.

### shareSelection

```dart
Future<void> shareSelection(SelectionChangedCause cause)
```

Launch the share interface for the current selection, as in the "Share..." edit menu button on iOS.

Currently this is only implemented for iOS and Android.

When 'obscureText' is true or the selection is empty, this function will not do anything

### showMagnifier

```dart
void showMagnifier(Offset positionToShow)
```

Shows the magnifier at the position given by `positionToShow`, if no magnifier exists.

Updates the magnifier to the position given by `positionToShow`, if a magnifier exits.

Does nothing if a magnifier couldn't be shown, such as when the selection overlay does not currently exist.

### showSpellCheckSuggestionsToolbar

```dart
bool showSpellCheckSuggestionsToolbar()
```

Shows toolbar with spell check suggestions of misspelled words that are available for click-and-replace.

### showToolbar

```dart
bool showToolbar()
```

override
Shows the selection toolbar at the location of the current cursor.

Returns `false` if a toolbar couldn't be shown, such as when the toolbar is already shown, or when no text selection currently exists.

### toggleToolbar

```dart
void toggleToolbar([bool hideHandles = true])
```

Toggles the visibility of the toolbar.

