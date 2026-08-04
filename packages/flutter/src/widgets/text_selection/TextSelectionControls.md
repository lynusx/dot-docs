---
title: TextSelectionControls
slug: TextSelectionControls-class
---

An interface for building the selection UI, to be provided by the implementer of the toolbar widget.

Parts of this class, including [buildToolbar], have been deprecated in favor of [EditableText.contextMenuBuilder], which is now the preferred way to customize the context menus.

## Use with [EditableText.contextMenuBuilder]

For backwards compatibility during the deprecation period, when [EditableText.selectionControls] is set to an object that does not mix in [TextSelectionHandleControls], [EditableText.contextMenuBuilder] is ignored in favor of the deprecated [buildToolbar].

To migrate code from [buildToolbar] to the preferred [EditableText.contextMenuBuilder], while still using [buildHandle], mix in [TextSelectionHandleControls] into the [TextSelectionControls] subclass when moving any toolbar code to a callback passed to [EditableText.contextMenuBuilder].

In due course, [buildToolbar] will be removed, and the mixin will no longer be necessary as a way to flag to the framework that the code has been migrated and does not expect [buildToolbar] to be called.

For more information, see <https://docs.flutter.dev/release/breaking-changes/context-menus>.

See also:

- [SelectionArea], which selects appropriate text selection controls based on the current platform.

## 实例方法

### buildHandle

```dart
Widget buildHandle(
  BuildContext context,
  TextSelectionHandleType type,
  double textLineHeight, [
  VoidCallback? onTap,
])
```

Builds a selection handle of the given `type`.

The top left corner of this widget is positioned at the bottom of the selection position.

The supplied [onTap] should be invoked when the handle is tapped, if such interaction is allowed. As a counterexample, the default selection handle on iOS [cupertinoTextSelectionControls] does not call [onTap] at all, since its handles are not meant to be tapped.

### buildToolbar

```dart
Widget buildToolbar(
  BuildContext context,
  Rect globalEditableRegion,
  double textLineHeight,
  Offset selectionMidpoint,
  List<TextSelectionPoint> endpoints,
  TextSelectionDelegate delegate,
  ValueListenable<ClipboardStatus>? clipboardStatus,
  Offset? lastSecondaryTapDownPosition,
)
```

Builds a toolbar near a text selection.

Typically displays buttons for copying and pasting text.

The [globalEditableRegion] parameter is the TextField size of the global coordinate system in logical pixels.

The [textLineHeight] parameter is the [RenderEditable.preferredLineHeight] of the [RenderEditable] we are building a toolbar for.

The [selectionMidpoint] parameter is a general calculation midpoint parameter of the toolbar. More detailed position information is computable from the [endpoints] parameter.

### canCopy

```dart
bool canCopy(TextSelectionDelegate delegate)
```

Whether the current selection of the text field managed by the given `delegate` can be copied to the [Clipboard].

By default, false is returned when nothing is selected in the text field.

Subclasses can use this to decide if they should expose the copy functionality to the user.

### canCut

```dart
bool canCut(TextSelectionDelegate delegate)
```

Whether the current selection of the text field managed by the given `delegate` can be removed from the text field and placed into the [Clipboard].

By default, false is returned when nothing is selected in the text field.

Subclasses can use this to decide if they should expose the cut functionality to the user.

### canPaste

```dart
bool canPaste(TextSelectionDelegate delegate)
```

Whether the text field managed by the given `delegate` supports pasting from the clipboard.

Subclasses can use this to decide if they should expose the paste functionality to the user.

This does not consider the contents of the clipboard. Subclasses may want to, for example, disallow pasting when the clipboard contains an empty string.

### canSelectAll

```dart
bool canSelectAll(TextSelectionDelegate delegate)
```

Whether the current selection of the text field managed by the given `delegate` can be extended to include the entire content of the text field.

Subclasses can use this to decide if they should expose the select all functionality to the user.

### getHandleAnchor

```dart
Offset getHandleAnchor(
  TextSelectionHandleType type,
  double textLineHeight,
)
```

Get the anchor point of the handle relative to itself. The anchor point is the point that is aligned with a specific point in the text. A handle often visually "points to" that location.

### getHandleSize

```dart
Size getHandleSize(double textLineHeight)
```

Returns the size of the selection handle.

### handleCopy

```dart
void handleCopy(TextSelectionDelegate delegate)
```

Call [TextSelectionDelegate.copySelection] to copy current selection.

This is called by subclasses when their copy affordance is activated by the user.

### handleCut

```dart
void handleCut(TextSelectionDelegate delegate)
```

Call [TextSelectionDelegate.cutSelection] to cut current selection.

This is called by subclasses when their cut affordance is activated by the user.

### handlePaste

```dart
Future<void> handlePaste(TextSelectionDelegate delegate)
```

Call [TextSelectionDelegate.pasteText] to paste text.

This is called by subclasses when their paste affordance is activated by the user.

This function is asynchronous since interacting with the clipboard is asynchronous. Race conditions may exist with this API as currently implemented.

### handleSelectAll

```dart
void handleSelectAll(TextSelectionDelegate delegate)
```

Call [TextSelectionDelegate.selectAll] to set the current selection to contain the entire text value.

Does not hide the toolbar.

This is called by subclasses when their select-all affordance is activated by the user.

