---
title: SearchCallback
slug: SearchCallback-typedef
---

```dart
typedef SearchCallback<T> =
    int? Function(List<DropdownMenuEntry<T>> entries, String query)
```

一个回调函数，返回与文本框当前内容匹配的项目索引。

如果不存在匹配项，则必须返回 null。

由 [DropdownMenu.searchCallback] 使用。
