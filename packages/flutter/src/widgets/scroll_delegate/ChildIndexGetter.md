---
title: ChildIndexGetter
slug: ChildIndexGetter-typedef
---

```dart
typedef ChildIndexGetter = int? Function(Key key)
```

在发生重新排序时，根据子组件的 `key` 查找其新索引。

若具有该 `key` 的子组件已不存在，则返回 null。

由 [SliverChildBuilderDelegate.findChildIndexCallback] 使用。
