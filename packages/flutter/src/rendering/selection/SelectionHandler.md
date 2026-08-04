---
title: SelectionHandler
slug: SelectionHandler-class
---

The abstract interface to handle [SelectionEvent]s.

This interface is extended by [Selectable] and [SelectionContainerDelegate] and is typically not used directly.

{@template flutter.rendering.SelectionHandler}
This class returns a [SelectionGeometry] as its [value], and is responsible to notify its listener when its selection geometry has changed as the result of receiving selection events.
{@endtemplate}

## 实例属性

### contentLength
no setter
The length of the content in this object.

## 实例方法

### dispatchSelectionEvent

```dart
SelectionResult dispatchSelectionEvent(SelectionEvent event)
```

Handles the [SelectionEvent] sent to this object.

The subclasses need to update their selections or delegate the [SelectionEvent]s to their subtrees.

The `event`s are subclasses of [SelectionEvent]. Check [SelectionEvent.type] to determine what kinds of event are dispatched to this handler and handle them accordingly.

See also:
- [SelectionEventType], which contains all of the possible types.

### getSelectedContent

```dart
SelectedContent? getSelectedContent()
```

Gets the selected content in this object.

Return `null` if nothing is selected.

### getSelection

```dart
SelectedContentRange? getSelection()
```

Gets the [SelectedContentRange] representing the selected range in this object.

When nothing is selected, subclasses should return `null`.

### pushHandleLayers

```dart
void pushHandleLayers(LayerLink? startHandle, LayerLink? endHandle)
```

Marks this handler to be responsible for pushing [LeaderLayer]s for the selection handles.

This handler is responsible for pushing the leader layers with the given layer links if they are not null. It is possible that only one layer is non-null if this handler is only responsible for pushing one layer link.

The `startHandle` needs to be placed at the visual location of selection start, the `endHandle` needs to be placed at the visual location of selection end. Typically, the visual locations should be the same as [SelectionGeometry.startSelectionPoint] and [SelectionGeometry.endSelectionPoint].

