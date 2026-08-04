---
title: TrackingScrollController
slug: TrackingScrollController-class
---

A [ScrollController] whose [initialScrollOffset] tracks its most recently updated [ScrollPosition].

This class can be used to synchronize the scroll offset of two or more lazily created scroll views that share a single [TrackingScrollController]. It tracks the most recently updated scroll position and reports it as its `initialScrollOffset`.

{@tool snippet}

In this example each [PageView] page contains a [ListView] and all three [ListView]'s share a [TrackingScrollController]. The scroll offsets of all three list views will track each other, to the extent that's possible given the different list lengths.

```dart
PageView(
  children: <Widget>[
    ListView(
      controller: _trackingScrollController,
      children: List<Widget>.generate(100, (int i) => Text('page 0 item $i')).toList(),
    ),
    ListView(
      controller: _trackingScrollController,
      children: List<Widget>.generate(200, (int i) => Text('page 1 item $i')).toList(),
    ),
    ListView(
     controller: _trackingScrollController,
     children: List<Widget>.generate(300, (int i) => Text('page 2 item $i')).toList(),
    ),
  ],
)
```
{@end-tool}

In this example the `_trackingController` would have been created by the stateful widget that built the widget tree.

## 构造函数

### new

```dart
TrackingScrollController({
  double initialScrollOffset,
  bool keepScrollOffset,
  String? debugLabel,
  ScrollControllerCallback? onAttach,
  ScrollControllerCallback? onDetach,
})
```

Creates a scroll controller that continually updates its [initialScrollOffset] to match the last scroll notification it received.

## 实例属性

### initialScrollOffset
override
no setter
Returns the scroll offset of the [mostRecentlyUpdatedPosition] or, if that is null, the initial scroll offset provided to the constructor.

See also:

- [ScrollController.initialScrollOffset], which this overrides.

### mostRecentlyUpdatedPosition
no setter
The last [ScrollPosition] to change. Returns null if there aren't any attached scroll positions, or there hasn't been any scrolling yet, or the last [ScrollPosition] to change has since been removed.

