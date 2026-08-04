---
title: ReplaceTextIntent
slug: ReplaceTextIntent-class
---

An [Intent] that represents a user interaction that attempts to modify the current [TextEditingValue] in an input field.

## 构造函数

### new

```dart
const ReplaceTextIntent(
  TextEditingValue currentTextEditingValue,
  String replacementText,
  TextRange replacementRange,
  SelectionChangedCause cause,
)
```

Creates a [ReplaceTextIntent].

## 实例属性

### cause
{@macro flutter.widgets.TextEditingIntents.cause}

### currentTextEditingValue
The [TextEditingValue] that this [Intent]'s action should perform on.

### replacementRange
The range of text in [currentTextEditingValue] that needs to be replaced.

### replacementText
The text to replace the original text within the [replacementRange] with.

