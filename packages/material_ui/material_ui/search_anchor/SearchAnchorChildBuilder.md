---
title: SearchAnchorChildBuilder
slug: SearchAnchorChildBuilder-typedef
---

```dart
typedef SearchAnchorChildBuilder =
    Widget Function(BuildContext context, SearchController controller)
```

创建一个用于打开搜索视图的 [Widget] 的函数签名。

传给 [SearchAnchor.builder] 的 `controller` 回调可用于打开搜索视图，并控制视图中的可编辑字段。
