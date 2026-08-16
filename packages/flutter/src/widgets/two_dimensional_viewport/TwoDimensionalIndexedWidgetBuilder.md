---
title: TwoDimensionalIndexedWidgetBuilder
slug: TwoDimensionalIndexedWidgetBuilder-typedef
---

```dart
typedef TwoDimensionalIndexedWidgetBuilder =
    Widget? Function(BuildContext context, ChildVicinity vicinity)
```

为给定 [ChildVicinity] 创建组件的函数签名（例如在 [TwoDimensionalScrollView] 中），但可能返回 null。

由 [TwoDimensionalChildBuilderDelegate.builder] 及其他子组件数量可能无法提前得知、需要惰性生成组件的 API 使用。

与大多数构建器不同，此回调可以返回 null，表示 [ChildVicinity.xIndex] 或 [ChildVicinity.yIndex] 超出范围。是否以及何时返回 null 才有效取决于该构建器的具体语义。例如，[TwoDimensionalChildBuilderDelegate.builder] 会在某一个或两个索引超出范围（该范围由 [TwoDimensionalChildBuilderDelegate.maxXIndex] 或 [TwoDimensionalChildBuilderDelegate.maxYIndex] 定义）时返回 null；因此在这种情况下，位置值决定了返回 null 是否有效。

另请参阅：

- [WidgetBuilder]，与此类似，但只接受一个 [BuildContext]。
- [NullableIndexedWidgetBuilder]，与此类似，但可能返回 null。
- [IndexedWidgetBuilder]，与此类似，但不可为 null。
