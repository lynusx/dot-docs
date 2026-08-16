---
title: ExtendSelectionToLineBreakIntent
slug: ExtendSelectionToLineBreakIntent-class
---

将当前选区从当前 [TextSelection.extent] 位置扩展（或移动）到由 [forward] 指定方向上最近的换行处。

另请参阅：

[ExpandSelectionToLineBreakIntent]，与此类似，但总是会增大选区。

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

创建一个 [ExtendSelectionToLineBreakIntent]。
