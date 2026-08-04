---
title: ExtendSelectionToLineBreakIntent
slug: ExtendSelectionToLineBreakIntent-class
---

Extends, or moves the current selection from the current [TextSelection.extent] position to the closest line break in the direction given by [forward].

See also:

[ExpandSelectionToLineBreakIntent], which is similar but always increases the size of the selection.

## 构造函数

### new

```dart
const ExtendSelectionToLineBreakIntent({
  required bool forward,
  required bool collapseSelection,
  bool collapseAtReversal = false,
  bool continuesAtWrap = false,
})
```

Creates an [ExtendSelectionToLineBreakIntent].

