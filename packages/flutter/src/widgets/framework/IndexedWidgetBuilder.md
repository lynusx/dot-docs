---
title: IndexedWidgetBuilder
slug: IndexedWidgetBuilder-typedef
---

```dart
typedef IndexedWidgetBuilder = Widget Function(BuildContext context, int index)
```

为给定索引（例如在列表中）创建组件的函数的函数签名。

被 [ListView.builder] 等使用懒生成组件的 API 所使用。

另请参阅：

- [WidgetBuilder]：与之类似，但只接收一个 [BuildContext]。
- [TransitionBuilder]：与之类似，但还会接收一个 child。
- [NullableIndexedWidgetBuilder]：与之类似，但可能返回 null。
