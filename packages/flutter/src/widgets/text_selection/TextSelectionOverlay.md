---
title: TextSelectionOverlay
slug: TextSelectionOverlay-class
---

An object that manages a pair of text selection handles for a [RenderEditable].

This class is a wrapper of [SelectionOverlay] to provide APIs specific for [RenderEditable]s. To manage selection handles for custom widgets, use [SelectionOverlay] instead.

## 构造函数

### new

```dart
TextSelectionOverlay({
  required TextEditingValue value,
  required BuildContext context,
  Widget? debugRequiredFor,
  required LayerLink toolbarLayerLink,
  required LayerLink startHandleLayerLink,
  required LayerLink endHandleLayerLink,
  required RenderEditable renderObject,
  TextSelectionControls? selectionControls,
  bool handlesVisible = false,
  required TextSelectionDelegate selectionDelegate,
  DragStartBehavior dragStartBehavior = DragStartBehavior.start,
  VoidCallback? onSelectionHandleTapped,
  ClipboardStatusNotifier? clipboardStatus,
  WidgetBuilder? contextMenuBuilder,
  required TextMagnifierConfiguration magnifierConfiguration,
})
```

Creates an object that manages overlay entries for selection handles.

The [context] must have an [Overlay] as an ancestor.

## 实例属性

### context
{@template flutter.widgets.SelectionOverlay.context}
The context in which the selection UI should appear.

This context must have an [Overlay] as an ancestor because this object will display the text selection handles in that [Overlay].
{@endtemplate}

### contextMenuBuilder
{@macro flutter.widgets.EditableText.contextMenuBuilder}

If not provided, no context menu will be built.

### handlesAreVisible
no setter
Whether the handles are currently visible.

### handlesVisible
no setter
Whether selection handles are visible.

Set to false if you want to hide the handles. Use this property to show or hide the handle without rebuilding them.

Defaults to false.

### magnifierExists
no setter
{@macro flutter.widgets.SelectionOverlay.magnifierExists}

### magnifierIsVisible
no setter
{@macro flutter.widgets.SelectionOverlay.magnifierIsVisible}

### renderObject
The editable line in which the selected text is being displayed.

### selectionControls
{@macro flutter.widgets.SelectionOverlay.selectionControls}

### selectionDelegate
{@macro flutter.widgets.SelectionOverlay.selectionDelegate}

### spellCheckToolbarIsVisible
no setter
Whether the spell check menu is currently visible.

See also:

- [toolbarIsVisible], which is whether any toolbar is visible.

### toolbarIsVisible
no setter
{@macro flutter.widgets.SelectionOverlay.toolbarIsVisible}

See also:

- [spellCheckToolbarIsVisible], which is only whether the spell check menu specifically is visible.

### value
no setter
Retrieve current value.

## 实例方法

### dispose

```dart
void dispose()
```

{@macro flutter.widgets.SelectionOverlay.dispose}

### hide

```dart
void hide()
```

{@macro flutter.widgets.SelectionOverlay.hide}

### hideHandles

```dart
void hideHandles()
```

{@macro flutter.widgets.SelectionOverlay.hideHandles}

### hideMagnifier

```dart
void hideMagnifier()
```

{@macro flutter.widgets.SelectionOverlay.hideMagnifier}

### hideToolbar

```dart
void hideToolbar()
```

{@macro flutter.widgets.SelectionOverlay.hideToolbar}

### showHandles

```dart
void showHandles()
```

{@macro flutter.widgets.SelectionOverlay.showHandles}

### showMagnifier

```dart
void showMagnifier(Offset positionToShow)
```

{@macro flutter.widgets.SelectionOverlay.showMagnifier}

### showSpellCheckSuggestionsToolbar

```dart
void showSpellCheckSuggestionsToolbar(
  WidgetBuilder spellCheckSuggestionsToolbarBuilder,
)
```

Shows toolbar with spell check suggestions of misspelled words that are available for click-and-replace.

### showToolbar

```dart
void showToolbar()
```

{@macro flutter.widgets.SelectionOverlay.showToolbar}

This method requires a fully laid-out render tree (as it calls [RenderBox.localToGlobal]), so it should not be called during the build or layout phases.

### update

```dart
void update(TextEditingValue newValue)
```

Updates the overlay after the selection has changed.

If this method is called while the [SchedulerBinding.schedulerPhase] is [SchedulerPhase.persistentCallbacks], i.e. during the build, layout, or paint phases (see [WidgetsBinding.drawFrame]), then the update is delayed until the post-frame callbacks phase. Otherwise the update is done synchronously. This means that it is safe to call during builds, but also that if you do call this during a build, the UI will not update until the next frame (i.e. many milliseconds later).

### updateForScroll

```dart
void updateForScroll()
```

Causes the overlay to update its rendering.

This is intended to be called when the [renderObject] may have changed its text metrics (e.g. because the text was scrolled).

### updateMagnifier

```dart
void updateMagnifier(Offset positionToShow)
```

{@macro flutter.widgets.SelectionOverlay.updateMagnifier}

