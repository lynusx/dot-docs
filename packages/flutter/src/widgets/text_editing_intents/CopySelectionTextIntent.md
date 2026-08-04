---
title: CopySelectionTextIntent
slug: CopySelectionTextIntent-class
---

An [Intent] that represents a user interaction that attempts to copy or cut the current selection in the field.

## 构造函数

### cut

```dart
const CopySelectionTextIntent.cut(SelectionChangedCause cause)
```

Creates an [Intent] that represents a user interaction that attempts to cut the current selection in the field.

## 静态属性

### copy
An [Intent] that represents a user interaction that attempts to copy the current selection in the field.

## 实例属性

### cause
{@macro flutter.widgets.TextEditingIntents.cause}

### collapseSelection
Whether the original text needs to be removed from the input field if the copy action was successful.

