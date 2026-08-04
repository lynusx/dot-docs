---
title: TextEditingDeltaReplacement
slug: TextEditingDeltaReplacement-class
---

A structure representing a replacement of a range of characters with a new sequence of text.

## 构造函数

### new

```dart
const TextEditingDeltaReplacement({
  required String oldText,
  required String replacementText,
  required TextRange replacedRange,
  required TextSelection selection,
  required TextRange composing,
})
```

Creates a replacement delta for a given change to the editing state.

The range that is being replaced can either grow or shrink based on the given replacement text.

A replacement can occur in cases such as auto-correct, suggestions, and when a selection is replaced by a single character.

{@macro flutter.services.TextEditingDelta.optIn}

## 实例属性

### replacedRange
The range in [oldText] that is being replaced.

### replacementText
The new text that is replacing [replacedRange] in [oldText].

### textReplaced
no setter
The original text that is being replaced in [oldText].

