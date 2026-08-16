---
title: ExpandSelectionToDocumentBoundaryIntent
slug: ExpandSelectionToDocumentBoundaryIntent-class
---

将当前选区扩展到由 [forward] 指定方向上的文档边界处。

与 [ExpandSelectionToLineBreakIntent] 不同，此操作会移动 extent，这与 MacOS 上的行为一致。

另请参阅：

[ExtendSelectionToDocumentBoundaryIntent]，与此类似，但总是移动 extent。

## 构造函数

### new

```dart
const ExpandSelectionToDocumentBoundaryIntent({required bool forward})
```

创建一个 [ExpandSelectionToDocumentBoundaryIntent]。
