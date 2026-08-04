---
title: SelectionOverlay
slug: SelectionOverlay-class
---

An object that manages a pair of selection handles and a toolbar.

The selection handles are displayed in the [Overlay] that most closely encloses the given [BuildContext].

## 构造函数

### new

```dart
SelectionOverlay({
  required BuildContext context,
  Widget? debugRequiredFor,
  required TextSelectionHandleType startHandleType,
  required double lineHeightAtStart,
  ValueListenable<bool>? startHandlesVisible,
  ValueChanged<DragStartDetails>? onStartHandleDragStart,
  ValueChanged<DragUpdateDetails>? onStartHandleDragUpdate,
  ValueChanged<DragEndDetails>? onStartHandleDragEnd,
  required TextSelectionHandleType endHandleType,
  required double lineHeightAtEnd,
  ValueListenable<bool>? endHandlesVisible,
  ValueChanged<DragStartDetails>? onEndHandleDragStart,
  ValueChanged<DragUpdateDetails>? onEndHandleDragUpdate,
  ValueChanged<DragEndDetails>? onEndHandleDragEnd,
  ValueListenable<bool>? toolbarVisible,
  required List<TextSelectionPoint> selectionEndpoints,
  required TextSelectionControls? selectionControls,
  required TextSelectionDelegate? selectionDelegate,
  required ClipboardStatusNotifier? clipboardStatus,
  required LayerLink startHandleLayerLink,
  required LayerLink endHandleLayerLink,
  required LayerLink toolbarLayerLink,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  VoidCallback? onSelectionHandleTapped,
  @Deprecated(
    'Use `contextMenuBuilder` in `showToolbar` instead. '
    'This feature was deprecated after v3.3.0-0.5.pre.',
  )
  Offset? toolbarLocation,
  TextMagnifierConfiguration magnifierConfiguration =
      TextMagnifierConfiguration.disabled,
})
```

Creates an object that manages overlay entries for selection handles.

The [context] must have an [Overlay] as an ancestor.

## 静态属性

### fadeDuration
Controls the fade-in and fade-out animations for the toolbar and handles.

## 实例属性

### clipboardStatus
Maintains the status of the clipboard for determining if its contents can be pasted or not.

Useful because the actual value of the clipboard can only be checked asynchronously (see [Clipboard.getData]).

### context
{@macro flutter.widgets.SelectionOverlay.context}

### debugRequiredFor
Debugging information for explaining why the [Overlay] is required.

### dragStartBehavior
Determines the way that drag start behavior is handled.

If set to [DragStartBehavior.start], handle drag behavior will begin at the position where the drag gesture won the arena. If set to [DragStartBehavior.down] it will begin at the position where a down event is first detected.

In general, setting this to [DragStartBehavior.start] will make drag animation smoother and setting it to [DragStartBehavior.down] will make drag behavior feel slightly more reactive.

By default, the drag start behavior is [DragStartBehavior.start].

See also:

- [DragGestureRecognizer.dragStartBehavior], which gives an example for the different behaviors.

### endHandleLayerLink
The objects supplied to the [CompositedTransformTarget] that wraps the location of end selection handle.

### endHandleType
no setter
The type of end selection handle.

Changing the value while the handles are visible causes them to rebuild.

### endHandlesVisible
Whether the end handle is visible.

If the value changes, the end handle uses [FadeTransition] to transition itself on and off the screen.

If this is null, the end selection handle will always be visible.

### isDraggingEndHandle
no setter
Whether the selection end handle is currently being dragged.

### isDraggingStartHandle
no setter
Whether the selection start handle is currently being dragged.

### lineHeightAtEnd
no setter
The line height at the selection end.

This value is used for calculating the size of the end selection handle.

Changing the value while the handles are visible causes them to rebuild.

### lineHeightAtStart
no setter
The line height at the selection start.

This value is used for calculating the size of the start selection handle.

Changing the value while the handles are visible causes them to rebuild.

### magnifierConfiguration
The configuration for the magnifier.

By default, [SelectionOverlay]'s [TextMagnifierConfiguration] is disabled.

{@macro flutter.widgets.magnifier.intro}

### magnifierExists
no setter
{@template flutter.widgets.SelectionOverlay.magnifierExists}
Whether the magnifier currently exists.

This differs from [magnifierIsVisible] in that the magnifier may exist in the overlay, but not be shown.
{@endtemplate}

### magnifierIsVisible
no setter
{@template flutter.widgets.SelectionOverlay.magnifierIsVisible}
Whether the magnifier is currently visible.
{@endtemplate}

### onEndHandleDragEnd
Called when the users lift their fingers after dragging the end selection handles.

### onEndHandleDragStart
Called when the users start dragging the end selection handles.

### onEndHandleDragUpdate
Called when the users drag the end selection handles to new locations.

### onSelectionHandleTapped
{@template flutter.widgets.SelectionOverlay.onSelectionHandleTapped}
A callback that's optionally invoked when a selection handle is tapped.

The [TextSelectionControls.buildHandle] implementation the text field uses decides where the handle's tap "hotspot" is, or whether the selection handle supports tap gestures at all. For instance, [MaterialTextSelectionControls] calls [onSelectionHandleTapped] when the selection handle's "knob" is tapped, while [CupertinoTextSelectionControls] builds a handle that's not sufficiently large for tapping (as it's not meant to be tapped) so it does not call [onSelectionHandleTapped] even when tapped.
{@endtemplate}

### onStartHandleDragEnd
Called when the users lift their fingers after dragging the start selection handles.

### onStartHandleDragStart
Called when the users start dragging the start selection handles.

### onStartHandleDragUpdate
Called when the users drag the start selection handles to new locations.

### selectionControls
{@template flutter.widgets.SelectionOverlay.selectionControls}
Builds text selection handles and toolbar.
{@endtemplate}

### selectionDelegate
{@template flutter.widgets.SelectionOverlay.selectionDelegate}
The delegate for manipulating the current selection in the owning text field.
{@endtemplate}

### selectionEndpoints
no setter
The text selection positions of selection start and end.

### startHandleLayerLink
The objects supplied to the [CompositedTransformTarget] that wraps the location of start selection handle.

### startHandleType
no setter
The type of start selection handle.

Changing the value while the handles are visible causes them to rebuild.

### startHandlesVisible
Whether the start handle is visible.

If the value changes, the start handle uses [FadeTransition] to transition itself on and off the screen.

If this is null, the start selection handle will always be visible.

### toolbarIsVisible
no setter
{@template flutter.widgets.SelectionOverlay.toolbarIsVisible}
Whether the toolbar is currently visible.

Includes both the text selection toolbar and the spell check menu.
{@endtemplate}

### toolbarLayerLink
The object supplied to the [CompositedTransformTarget] that wraps the text field.

### toolbarLocation
no setter
The location of where the toolbar should be drawn in relative to the location of [toolbarLayerLink].

If this is null, the toolbar is drawn based on [selectionEndpoints] and the rect of render object of [context].

This is useful for displaying toolbars at the mouse right-click locations in desktop devices.

### toolbarVisible
Whether the toolbar is visible.

If the value changes, the toolbar uses [FadeTransition] to transition itself on and off the screen.

If this is null the toolbar will always be visible.

## 实例方法

### dispose

```dart
void dispose()
```

{@template flutter.widgets.SelectionOverlay.dispose}
Disposes this object and release resources.
{@endtemplate}

### hide

```dart
void hide()
```

{@template flutter.widgets.SelectionOverlay.hide}
Hides the entire overlay including the toolbar and the handles.
{@endtemplate}

### hideHandles

```dart
void hideHandles()
```

{@template flutter.widgets.SelectionOverlay.hideHandles}
Destroys the handles by removing them from overlay.
{@endtemplate}

### hideMagnifier

```dart
void hideMagnifier()
```

{@template flutter.widgets.SelectionOverlay.hideMagnifier}
Hide the current magnifier.

This does nothing if there is no magnifier.
{@endtemplate}

### hideToolbar

```dart
void hideToolbar()
```

{@template flutter.widgets.SelectionOverlay.hideToolbar}
Hides the toolbar part of the overlay.

To hide the whole overlay, see [hide].
{@endtemplate}

### markNeedsBuild

```dart
void markNeedsBuild()
```

Rebuilds the selection toolbar or handles if they are present.

### showHandles

```dart
void showHandles()
```

{@template flutter.widgets.SelectionOverlay.showHandles}
Builds the handles by inserting them into the [context]'s overlay.
{@endtemplate}

### showMagnifier

```dart
void showMagnifier(MagnifierInfo initialMagnifierInfo)
```

{@template flutter.widgets.SelectionOverlay.showMagnifier}
Shows the magnifier, and hides the toolbar if it was showing when [showMagnifier] was called. This is safe to call on platforms not mobile, since a magnifierBuilder will not be provided, or the magnifierBuilder will return null on platforms not mobile.

This is NOT the source of truth for if the magnifier is up or not, since magnifiers may hide themselves. If this info is needed, check [MagnifierController.shown].
{@endtemplate}

### showSpellCheckSuggestionsToolbar

```dart
void showSpellCheckSuggestionsToolbar({
  BuildContext? context,
  required WidgetBuilder builder,
})
```

Shows toolbar with spell check suggestions of misspelled words that are available for click-and-replace.

### showToolbar

```dart
void showToolbar({
  BuildContext? context,
  WidgetBuilder? contextMenuBuilder,
})
```

{@template flutter.widgets.SelectionOverlay.showToolbar}
Shows the toolbar by inserting it into the [context]'s overlay.
{@endtemplate}

### updateMagnifier

```dart
void updateMagnifier(MagnifierInfo magnifierInfo)
```

{@template flutter.widgets.SelectionOverlay.updateMagnifier}
Update the current magnifier with new selection data, so the magnifier can respond accordingly.

If the magnifier is not shown, this still updates the magnifier position because the magnifier may have hidden itself and is looking for a cue to reshow itself.

If there is no magnifier in the overlay, this does nothing.
{@endtemplate}

