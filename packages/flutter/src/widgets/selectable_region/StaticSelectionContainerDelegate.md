---
title: StaticSelectionContainerDelegate
slug: StaticSelectionContainerDelegate-class
---

A delegate that manages updating multiple [Selectable] children where the [Selectable]s do not change or move around frequently.

This delegate keeps track of the [Selectable]s that received start or end [SelectionEvent]s and the global locations of those events to accurately synthesize [SelectionEvent]s for children [Selectable]s when needed.

When a new [SelectionEdgeUpdateEvent] is dispatched to a [Selectable], this delegate checks whether the [Selectable] has already received a selection update for each edge that currently exists, and synthesizes an event for the edges that have not yet received an update. This synthesized event is dispatched before dispatching the new event.

For example, if we have an existing start edge for this delegate and a [Selectable] child receives an end [SelectionEdgeUpdateEvent] and the child hasn't received a start [SelectionEdgeUpdateEvent], we synthesize a start [SelectionEdgeUpdateEvent] for the child [Selectable] and dispatch it before dispatching the original end [SelectionEdgeUpdateEvent].

See also:

- [MultiSelectableSelectionContainerDelegate], for the class that provides the main implementation details of this [SelectionContainerDelegate].

## 实例方法

### clearInternalSelectionState

```dart
void clearInternalSelectionState()
```

Clears the internal selection state.

This indicates that no [Selectable] child under this delegate has received start or end events, and resets any tracked global locations for start and end [SelectionEdgeUpdateEvent]s.

### clearInternalSelectionStateForSelectable

```dart
void clearInternalSelectionStateForSelectable(Selectable selectable)
```

Clears the internal selection state for a given [Selectable].

This indicates that the given `selectable` has neither received a start or end [SelectionEdgeUpdateEvent]s.

Subclasses should call this method to clean up state added in [didReceiveSelectionEventFor] and [didReceiveSelectionBoundaryEvents].

### didReceiveSelectionBoundaryEvents

```dart
void didReceiveSelectionBoundaryEvents()
```

Updates the internal selection state after a [SelectionEvent] that selects a boundary such as: [SelectWordSelectionEvent], [SelectParagraphSelectionEvent], and [SelectAllSelectionEvent].

Call this method after determining the new selection as a result of a [SelectionEvent] that selects a boundary. The [currentSelectionStartIndex] and [currentSelectionEndIndex] should be set to valid values at the time this method is called.

Subclasses should call [clearInternalSelectionStateForSelectable] to clean up any state added by this method, for example when removing a [Selectable] from this delegate.

### didReceiveSelectionEventFor

```dart
void didReceiveSelectionEventFor({
  required Selectable selectable,
  bool? forEnd,
})
```

Tracks whether a selection edge update event for a given [Selectable] was received.

When `forEnd` is true, the [Selectable] will be registered as having received an end event. When false, the [Selectable] is registered as having received a start event.

When `forEnd` is null, the [Selectable] will be registered as having received both start and end events.

Call this method when a [SelectionEvent] is dispatched to a child selectable managed by this delegate.

Subclasses should call [clearInternalSelectionStateForSelectable] to clean up any state added by this method, for example when removing a [Selectable] from this delegate.

### ensureChildUpdated

```dart
void ensureChildUpdated(Selectable selectable)
```

override
Ensures the `selectable` child has received the most up to date selection events.

This method is called when: 1. A new [Selectable] is added to the delegate, and its screen location falls into the previous selection. 2. Before a [SelectionEvent] of type [SelectionEventType.startEdgeUpdate], [SelectionEventType.endEdgeUpdate], [SelectionEventType.granularlyExtendSelection], or [SelectionEventType.directionallyExtendSelection] is dispatched to a [Selectable] child.

### updateLastSelectionEdgeLocation

```dart
void updateLastSelectionEdgeLocation({
  required Offset globalSelectionEdgeLocation,
  required bool forEnd,
})
```

Updates the last selection edge location of the edge specified by `forEnd` to the provided `globalSelectionEdgeLocation`.

