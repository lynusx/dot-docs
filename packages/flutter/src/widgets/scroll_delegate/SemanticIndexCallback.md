---
title: SemanticIndexCallback
slug: SemanticIndexCallback-typedef
---

```dart
typedef SemanticIndexCallback = int? Function(Widget widget, int localIndex)
```

根据组件和局部索引生成语义索引的回调。

返回 null 可阻止某个组件获得索引。

语义索引用于标记子语义节点，以便在滚动视图中进行无障碍播报。

另请参阅：

- [CustomScrollView]，了解滚动语义的说明。
- [SliverChildBuilderDelegate]，了解如何使用该索引生成机制的说明。
