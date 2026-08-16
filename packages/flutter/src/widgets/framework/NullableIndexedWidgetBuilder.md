---
title: NullableIndexedWidgetBuilder
slug: NullableIndexedWidgetBuilder-typedef
---

```dart
typedef NullableIndexedWidgetBuilder =
    Widget? Function(BuildContext context, int index)
```

为给定索引（例如在列表中）创建组件的函数的函数签名，但可能返回 null。

被 [SliverChildBuilderDelegate.builder] 等在子元素数量无法提前得知的情况下使用懒生成组件的 API 所使用。

与大多数构建器不同，这个回调可以返回 null，表示该索引超出了范围。是否以及何时这样做是有效的，取决于具体构建器的语义。例如，[SliverChildBuilderDelegate.builder] 会在索引超出由 [SliverChildBuilderDelegate.childCount] 所定义的范围时返回 null；因此在这种情况下，`index` 参数的值会决定返回 null 是否有效。

另请参阅：

- [WidgetBuilder]：与之类似，但只接收一个 [BuildContext]。
- [TransitionBuilder]：与之类似，但还会接收一个 child。
- [IndexedWidgetBuilder]：与之类似，但不可为空。
