---
title: TextEditingDeltaInsertion
slug: TextEditingDeltaInsertion-class
---

A structure representing an insertion of a single/or contiguous sequence of characters at some offset of an editing state.

## 构造函数

### new

```dart
const TextEditingDeltaInsertion({
  required String oldText,
  required String textInserted,
  required int insertionOffset,
  required TextSelection selection,
  required TextRange composing,
})
```

Creates an insertion delta for a given change to the editing state.

{@template flutter.services.TextEditingDelta.optIn}
See also:

- [TextInputConfiguration], to opt-in your [DeltaTextInputClient] to receive [TextEditingDelta]'s you must set [TextInputConfiguration.enableDeltaModel] to true.
{@endtemplate}

## 实例属性

### insertionOffset
The offset in the [oldText] where the insertion begins.

### textInserted
The text that is being inserted into [oldText].

