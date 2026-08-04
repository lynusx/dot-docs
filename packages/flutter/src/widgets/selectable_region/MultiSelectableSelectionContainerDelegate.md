---
title: MultiSelectableSelectionContainerDelegate
slug: MultiSelectableSelectionContainerDelegate-class
---

A delegate that handles events and updates for multiple [Selectable] children.

Updates are optimized by tracking which [Selectable]s reside on the edges of a selection. Subclasses should implement [ensureChildUpdated] to describe how a [Selectable] should behave when added to a selection.

## 构造函数

### new

```dart
MultiSelectableSelectionContainerDelegate()
```

Creates an instance of [MultiSelectableSelectionContainerDelegate].

## 实例属性

### compareOrder
no setter
The compare function this delegate used for determining the selection order of the selectables.

Defaults to screen order.

### contentLength
override
no setter
The total length of the content under this [SelectionContainerDelegate].

This value is derived from the [Selectable.contentLength] of each [Selectable] managed by this delegate.

### currentSelectionEndIndex
The current [Selectable] that contains the selection end edge.

### currentSelectionStartIndex
The current [Selectable] that contains the selection start edge.

### selectables
Gets the list of [Selectable]s this delegate is managing.

## 实例方法

### didChangeSelectables

```dart
void didChangeSelectables()
```

Called when this delegate finishes updating the [Selectable]s.

### dispatchSelectionEventToChild

```dart
SelectionResult dispatchSelectionEventToChild(
  Selectable selectable,
  SelectionEvent event,
)
```

Dispatches a selection event to a specific [Selectable].

Override this method if subclasses need to generate additional events or treatments prior to sending the [SelectionEvent].

### ensureChildUpdated

```dart
void ensureChildUpdated(Selectable selectable)
```

Ensures the [Selectable] child has received up to date selection event.

This method is called when a new [Selectable] is added to the delegate, and its screen location falls into the previous selection.

Subclasses are responsible for updating the selection of this newly added [Selectable].

### getSelectedContent

```dart
SelectedContent? getSelectedContent()
```

override
Copies the selected contents of all [Selectable]s.

### getSelection

```dart
SelectedContentRange? getSelection()
```

override
Returns a [SelectedContentRange] considering the [SelectedContentRange] from each [Selectable] child managed under this delegate.

When nothing is selected or either selection edge has not been set, this method will return `null`.

### getSelectionGeometry

```dart
SelectionGeometry getSelectionGeometry()
```

Gets the combined [SelectionGeometry] for child [Selectable]s.

### handleClearSelection

```dart
SelectionResult handleClearSelection(ClearSelectionEvent event)
```

Removes the selection of all [Selectable]s this delegate manages.

### handleDirectionallyExtendSelection

```dart
SelectionResult handleDirectionallyExtendSelection(
  DirectionallyExtendSelectionEvent event,
)
```

Extend current selection in a certain [TextGranularity].

### handleGranularlyExtendSelection

```dart
SelectionResult handleGranularlyExtendSelection(
  GranularlyExtendSelectionEvent event,
)
```

Extend current selection in a certain [TextGranularity].

### handleSelectAll

```dart
SelectionResult handleSelectAll(SelectAllSelectionEvent event)
```

Selects all contents of all [Selectable]s.

### handleSelectParagraph

```dart
SelectionResult handleSelectParagraph(
  SelectParagraphSelectionEvent event,
)
```

Selects a paragraph in a [Selectable] at the location [SelectParagraphSelectionEvent.globalPosition].

### handleSelectWord

```dart
SelectionResult handleSelectWord(SelectWordSelectionEvent event)
```

Selects a word in a [Selectable] at the location [SelectWordSelectionEvent.globalPosition].

### handleSelectionEdgeUpdate

```dart
SelectionResult handleSelectionEdgeUpdate(
  SelectionEdgeUpdateEvent event,
)
```

Updates the selection edges.

### layoutDidChange

```dart
void layoutDidChange()
```

Notifies this delegate that layout of the container has changed.

