---
title: SelectionPoint
slug: SelectionPoint-class
---

The geometry information of a selection point.

## 构造函数

### new

```dart
const SelectionPoint({
  required Offset localPosition,
  required double lineHeight,
  required TextSelectionHandleType handleType,
})
```

Creates a selection point object.

## 实例属性

### handleType
The selection handle type that should be used at the selection point.

This is used for building the mobile selection handle.

### lineHeight
The line height at the selection point.

### localPosition
The position of the selection point in the local coordinates of the containing [Selectable].

