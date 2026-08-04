---
title: ExtendSelectionToDocumentBoundaryIntent
slug: ExtendSelectionToDocumentBoundaryIntent-class
---

Extends, or moves the current selection from the current [TextSelection.extent] position to the start or the end of the document.

See also:

[ExtendSelectionToDocumentBoundaryIntent], which is similar but always increases the size of the selection.

## 构造函数

### new

```dart
const ExtendSelectionToDocumentBoundaryIntent({
  required bool forward,
  required bool collapseSelection,
})
```

Creates an [ExtendSelectionToDocumentBoundaryIntent].

