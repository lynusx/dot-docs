---
title: SuggestionsBuilder
slug: SuggestionsBuilder-typedef
---

```dart
typedef SuggestionsBuilder =
    FutureOr<Iterable<Widget>> Function(
      BuildContext context,
      SearchController controller,
    )
```

创建一个 [Widget]、根据搜索栏中的输入内容构建建议列表的函数签名。

传给 [SearchAnchor.suggestionsBuilder] 的 `controller` 回调可用于关闭搜索视图，并控制视图中的可编辑字段。
