---
title: RawFloatingCursorPoint
slug: RawFloatingCursorPoint-class
---

The current state and position of the floating cursor.

See also:

- [FloatingCursorDragState], which explains the floating cursor feature in detail.

## 构造函数

### new

```dart
RawFloatingCursorPoint({
  Offset? offset,
  (Offset, TextPosition)? startLocation,
  required FloatingCursorDragState state,
})
```

Creates information for setting the position and state of a floating cursor.

[state] must not be null and [offset] must not be null if the state is [FloatingCursorDragState.Update].

## 实例属性

### offset
The raw position of the floating cursor as determined by the iOS sdk.

### startLocation
Represents the starting location when initiating a floating cursor via long press. This is a tuple where the first item is the local offset and the second item is the new caret position. This is only non-null when a floating cursor is started.

### state
The state of the floating cursor.

