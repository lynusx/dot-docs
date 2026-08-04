---
title: SelectParagraphSelectionEvent
slug: SelectParagraphSelectionEvent-class
---

Selects the entire paragraph at the location.

This event can be sent as the result of a triple click to select.

## 构造函数

### new

```dart
const SelectParagraphSelectionEvent({
  required Offset globalPosition,
  bool absorb = false,
})
```

Creates a select paragraph event at the [globalPosition].

## 实例属性

### absorb
Whether the selectable receiving the event should be absorbed into an encompassing paragraph.

### globalPosition
The position in global coordinates to select paragraph at.

