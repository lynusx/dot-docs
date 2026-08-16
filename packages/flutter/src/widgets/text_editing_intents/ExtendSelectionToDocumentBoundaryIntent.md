---
title: ExtendSelectionToDocumentBoundaryIntent
slug: ExtendSelectionToDocumentBoundaryIntent-class
---

将当前选区从当前 [TextSelection.extent] 位置扩展（或移动）到文档的开头或结尾处。

另请参阅：

[ExtendSelectionToDocumentBoundaryIntent]，与此类似，但总是会增大选区。

## 构造函数

### new

```dart
const ExtendSelectionToDocumentBoundaryIntent({
  required bool forward,
  required bool collapseSelection,
})
```

创建一个 [ExtendSelectionToDocumentBoundaryIntent]。
