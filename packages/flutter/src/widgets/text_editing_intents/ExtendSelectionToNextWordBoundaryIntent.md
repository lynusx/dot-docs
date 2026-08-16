---
title: ExtendSelectionToNextWordBoundaryIntent
slug: ExtendSelectionToNextWordBoundaryIntent-class
---

将当前选区从当前 [TextSelection.extent] 位置扩展（或移动）到上一个或下一个单词边界处。

## 构造函数

### new

```dart
const ExtendSelectionToNextWordBoundaryIntent({
  required bool forward,
  required bool collapseSelection,
})
```

创建一个 [ExtendSelectionToNextWordBoundaryIntent]。
