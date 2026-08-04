---
title: ExpandSelectionToDocumentBoundaryIntent
slug: ExpandSelectionToDocumentBoundaryIntent-class
---

Expands the current selection to the document boundary in the direction given by [forward].

Unlike [ExpandSelectionToLineBreakIntent], the extent will be moved, which matches the behavior on MacOS.

See also:

[ExtendSelectionToDocumentBoundaryIntent], which is similar but always moves the extent.

## 构造函数

### new

```dart
const ExpandSelectionToDocumentBoundaryIntent({required bool forward})
```

Creates an [ExpandSelectionToDocumentBoundaryIntent].

