---
title: StaticSelectionContainerDelegate
slug: StaticSelectionContainerDelegate-class
---

一个委托，用于管理多个 [Selectable] 子项的更新，这些子项不会频繁变化或移动位置。

此委托会跟踪哪些 [Selectable] 已收到起始或结束 [SelectionEvent]，以及这些事件对应的全局位置，以便在需要时为子 [Selectable] 精确合成 [SelectionEvent]。

当有新的 [SelectionEdgeUpdateEvent] 分发给某个 [Selectable] 时，此委托会检查该 [Selectable] 是否已针对当前存在的每条边缘收到过选区更新，并为尚未收到更新的边缘合成一个事件。这个合成的事件会在分发新事件之前先被分发。

举例来说，如果此委托已存在一条起始边缘，而某个 [Selectable] 子项收到了一个结束 [SelectionEdgeUpdateEvent]，但该子项尚未收到过起始 [SelectionEdgeUpdateEvent]，那么我们会为该子 [Selectable] 合成一个起始 [SelectionEdgeUpdateEvent]，并在分发原始的结束 [SelectionEdgeUpdateEvent] 之前先分发它。

另请参阅：

- [MultiSelectableSelectionContainerDelegate]，该类提供了此 [SelectionContainerDelegate] 的主要实现细节。

## 实例方法

### clearInternalSelectionState

```dart
void clearInternalSelectionState()
```

清除内部选区状态。

这表示此委托下没有任何 [Selectable] 子项收到过起始或结束事件，并重置所有已跟踪的起始和结束 [SelectionEdgeUpdateEvent] 的全局位置。

### clearInternalSelectionStateForSelectable

```dart
void clearInternalSelectionStateForSelectable(Selectable selectable)
```

清除指定 [Selectable] 的内部选区状态。

这表示给定的 `selectable` 既未收到过起始 [SelectionEdgeUpdateEvent]，也未收到过结束 [SelectionEdgeUpdateEvent]。

子类应调用此方法来清理 [didReceiveSelectionEventFor] 和 [didReceiveSelectionBoundaryEvents] 中添加的状态。

### didReceiveSelectionBoundaryEvents

```dart
void didReceiveSelectionBoundaryEvents()
```

在收到选中某个边界的 [SelectionEvent]（例如 [SelectWordSelectionEvent]、[SelectParagraphSelectionEvent] 和 [SelectAllSelectionEvent]）之后，更新内部选区状态。

在因某个选中边界的 [SelectionEvent] 而确定新选区之后调用此方法。调用此方法时，[currentSelectionStartIndex] 和 [currentSelectionEndIndex] 应已被设置为有效值。

子类应调用 [clearInternalSelectionStateForSelectable] 来清理此方法所添加的状态，例如在从此委托中移除某个 [Selectable] 时。

### didReceiveSelectionEventFor

```dart
void didReceiveSelectionEventFor({
  required Selectable selectable,
  bool? forEnd,
})
```

跟踪是否已收到针对给定 [Selectable] 的选区边缘更新事件。

当 `forEnd` 为 true 时，该 [Selectable] 会被记录为已收到结束事件；为 false 时，会被记录为已收到起始事件。

当 `forEnd` 为 null 时，该 [Selectable] 会被记录为已同时收到起始和结束事件。

当有 [SelectionEvent] 被分发给此委托管理的子可选项时，调用此方法。

子类应调用 [clearInternalSelectionStateForSelectable] 来清理此方法所添加的状态，例如在从此委托中移除某个 [Selectable] 时。

### ensureChildUpdated

```dart
void ensureChildUpdated(Selectable selectable)
```

override
确保 `selectable` 子项已收到最新的选择事件。

此方法在以下情况下被调用：1. 有新的 [Selectable] 加入委托，且其屏幕位置落入先前的选区内。2. 在将类型为 [SelectionEventType.startEdgeUpdate]、[SelectionEventType.endEdgeUpdate]、[SelectionEventType.granularlyExtendSelection] 或 [SelectionEventType.directionallyExtendSelection] 的 [SelectionEvent] 分发给某个 [Selectable] 子项之前。

### updateLastSelectionEdgeLocation

```dart
void updateLastSelectionEdgeLocation({
  required Offset globalSelectionEdgeLocation,
  required bool forEnd,
})
```

将 `forEnd` 指定的那条边缘的最后选区位置更新为所提供的 `globalSelectionEdgeLocation`。
