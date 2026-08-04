---
title: UndoHistoryValue
slug: UndoHistoryValue-class
---

Represents whether the current undo stack can undo or redo.

## 构造函数

### new

```dart
const UndoHistoryValue({bool canUndo = false, bool canRedo = false})
```

Creates a value for whether the current undo stack can undo or redo.

The [canUndo] and [canRedo] arguments must have a value, but default to false.

## 静态属性

### empty
A value corresponding to an undo stack that can neither undo nor redo.

## 实例属性

### canRedo
Whether the current undo stack can perform a redo operation.

### canUndo
Whether the current undo stack can perform an undo operation.

