---
title: UpdateSelectionIntent
slug: UpdateSelectionIntent-class
---

An [Intent] that represents a user interaction that attempts to change the selection in an input field.

## 构造函数

### new

```dart
const UpdateSelectionIntent(
  TextEditingValue currentTextEditingValue,
  TextSelection newSelection,
  SelectionChangedCause cause,
)
```

Creates an [UpdateSelectionIntent].

## 实例属性

### cause
{@macro flutter.widgets.TextEditingIntents.cause}

### currentTextEditingValue
The [TextEditingValue] that this [Intent]'s action should perform on.

### newSelection
The new [TextSelection] the input field should adopt.

