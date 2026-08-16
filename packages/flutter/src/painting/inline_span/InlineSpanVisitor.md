---
title: InlineSpanVisitor
slug: InlineSpanVisitor-typedef
---

```dart
typedef InlineSpanVisitor = bool Function(InlineSpan span)
```

在 [InlineSpan.visitChildren] 遍历 [InlineSpan] 树时，对每个 span 调用。

当遍历应继续时返回 true，当应停止访问后续 [InlineSpan] 时返回 false。
