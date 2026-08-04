---
title: DeleteCharacterIntent
slug: DeleteCharacterIntent-class
---

Deletes the character before or after the caret location, based on whether `forward` is true.

{@template flutter.widgets.TextEditingIntents.logicalOrder}
{@endtemplate}

Typically a text field will not respond to this intent if it has no active caret ([TextSelection.isValid] is false for the current selection).

## 构造函数

### new

```dart
const DeleteCharacterIntent({required bool forward})
```

Creates a [DeleteCharacterIntent].

