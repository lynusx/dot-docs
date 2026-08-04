---
title: TextEditingDelta
slug: TextEditingDelta-class
---

A structure representing a granular change that has occurred to the editing state as a result of text editing.

See also:

- [TextEditingDeltaInsertion], a delta representing an insertion.
- [TextEditingDeltaDeletion], a delta representing a deletion.
- [TextEditingDeltaReplacement], a delta representing a replacement.
- [TextEditingDeltaNonTextUpdate], a delta representing an update to the selection and/or composing region.
- [TextInputConfiguration], to opt-in your [DeltaTextInputClient] to receive [TextEditingDelta]'s you must set [TextInputConfiguration.enableDeltaModel] to true.

## 构造函数

### new

```dart
const TextEditingDelta({
  required String oldText,
  required TextSelection selection,
  required TextRange composing,
})
```

Creates a delta for a given change to the editing state.

### fromJSON

```dart
TextEditingDelta.fromJSON(Map<String, dynamic> encoded)
```

Creates an instance of this class from a JSON object by inferring the type of delta based on values sent from the engine.

## 实例属性

### composing
The range of text that is still being composed after the delta has been applied.

### oldText
The old text state before the delta has occurred.

### selection
The range of text that is currently selected after the delta has been applied.

## 实例方法

### apply

```dart
TextEditingValue apply(TextEditingValue value)
```

This method will take the given [TextEditingValue] and return a new [TextEditingValue] with that instance of [TextEditingDelta] applied to it.

