---
title: TextEditingDeltaNonTextUpdate
slug: TextEditingDeltaNonTextUpdate-class
---

A structure representing changes to the selection and/or composing regions of an editing state and no changes to the text value.

## 构造函数

### new

```dart
const TextEditingDeltaNonTextUpdate({
  required String oldText,
  required TextSelection selection,
  required TextRange composing,
})
```

Creates a delta representing no updates to the text value of the current editing state. This delta includes updates to the selection and/or composing regions.

A situation where this delta would be created is when dragging the selection handles. There are no changes to the text, but there are updates to the selection and potentially the composing region as well.

{@macro flutter.services.TextEditingDelta.optIn}

