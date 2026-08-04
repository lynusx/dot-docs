---
title: TextEditingDeltaDeletion
slug: TextEditingDeltaDeletion-class
---

A structure representing the deletion of a single/or contiguous sequence of characters in an editing state.

## 构造函数

### new

```dart
const TextEditingDeltaDeletion({
  required String oldText,
  required TextRange deletedRange,
  required TextSelection selection,
  required TextRange composing,
})
```

Creates a deletion delta for a given change to the editing state.

{@macro flutter.services.TextEditingDelta.optIn}

## 实例属性

### deletedRange
The range in [oldText] that is being deleted.

### textDeleted
no setter
The text from [oldText] that is being deleted.

