---
title: ExtendSelectionToNextParagraphBoundaryOrCaretLocationIntent
slug: ExtendSelectionToNextParagraphBoundaryOrCaretLocationIntent-class
---

根据 [forward] 参数，将当前选区从当前 [TextSelection.extent] 位置扩展（或移动）到上一个或下一个段落边界处。

此 [Intent] 通常与 [ExtendSelectionToNextParagraphBoundaryIntent] 效果相同，唯一区别是当 [TextSelection.base] 与 [TextSelection.extent] 的顺序本会发生反转时，它会将选区折叠。

此行为通常仅在 MacOS 上使用。

## 构造函数

### new

```dart
const ExtendSelectionToNextParagraphBoundaryOrCaretLocationIntent({
  required bool forward,
})
```

创建一个 [ExtendSelectionToNextParagraphBoundaryOrCaretLocationIntent]。
