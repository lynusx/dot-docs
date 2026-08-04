---
title: DirectionallyExtendSelectionEvent
slug: DirectionallyExtendSelectionEvent-class
---

Extends the current selection with respect to a [direction].

To handle this event, move the associated selection edge, as dictated by [isEnd], according to the [direction].

The movements are always based on [dx]. The value is in global coordinates and is the horizontal offset the selection edge should move to when moving to across lines.

## 构造函数

### new

```dart
const DirectionallyExtendSelectionEvent({
  required double dx,
  required bool isEnd,
  required SelectionExtendDirection direction,
})
```

Creates a [DirectionallyExtendSelectionEvent].

## 实例属性

### direction
The directional movement of this event.

See also:
- [SelectionExtendDirection], which explains how to handle each enum.

### dx
The horizontal offset the selection should move to.

The offset is in global coordinates.

### isEnd
Whether this event is updating the end selection edge.

## 实例方法

### copyWith

```dart
DirectionallyExtendSelectionEvent copyWith({
  double? dx,
  bool? isEnd,
  SelectionExtendDirection? direction,
})
```

Makes a copy of this object with its property replaced with the new values.

