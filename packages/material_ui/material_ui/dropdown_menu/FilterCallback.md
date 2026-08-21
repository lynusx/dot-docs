---
title: FilterCallback
slug: FilterCallback-typedef
---

```dart
typedef FilterCallback<T> =
    List<DropdownMenuEntry<T>> Function(
      List<DropdownMenuEntry<T>> entries,
      String filter,
    )
```

一个回调函数，返回与当前所应用过滤条件匹配的项目列表。

由 [DropdownMenu.filterCallback] 使用。
