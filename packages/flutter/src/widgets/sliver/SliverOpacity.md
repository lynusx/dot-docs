---
title: SliverOpacity
slug: SliverOpacity-class
---

一个使其 sliver 子组件部分透明的 sliver 组件。

该类会将其 sliver 子组件绘制到一个中间缓冲区中，然后将该 sliver 以部分透明的方式混合回场景中。

对于 0.0 和 1.0 以外的透明度值，由于需要将 sliver 子组件绘制到一个中间缓冲区中，该类的开销相对较大。当值为 0.0 时，sliver 子组件完全不会被绘制。当值为 1.0 时，sliver 子组件会立即被绘制，而不经过中间缓冲区。

{@tool dartpad}

此示例展示了当 `_visible` 成员字段为 true 时显示 [SliverList]，为 false 时将其隐藏。

这比按需从树中添加和移除该 sliver 子组件效率更高，但不会影响列表的可滚动量（[SliverList] 依然存在，只是不可见）。

** See code in examples/api/lib/widgets/sliver/sliver_opacity.1.dart **
{@end-tool}

另请参阅：

- [Opacity]：可以通过 [RenderBox] 布局协议为其子组件应用统一的 alpha 效果。
- [AnimatedOpacity]：内部使用动画高效地为 [Opacity] 添加动画效果。
- [SliverVisibility]：能更高效地隐藏子组件（但不够精细，因为它只能表现为可见或隐藏，而不支持分数透明度值）。具体而言，[SliverVisibility.maintain] 构造函数等效于使用取值为 `0.0` 或 `1.0` 的 sliver 透明度组件。

## 构造函数

### new

```dart
const SliverOpacity({
  Key? key,
  required double opacity,
  bool alwaysIncludeSemantics = false,
  Widget? sliver,
})
```

创建一个使其 sliver 子组件部分透明的 sliver。

[opacity] 参数必须在零到一之间（含边界值）。

## 实例属性

### alwaysIncludeSemantics

是否始终包含该 sliver 子组件的语义信息。

默认值为 false。

当为 true 时，无论透明度如何设置，该 sliver 子组件的语义信息都会像该组件完全可见一样对外暴露。这在标签可能因动画而被隐藏、但本应贡献相关语义的情况下会很有用。

### opacity

用于缩放该 sliver 子组件 alpha 值的比例。

透明度为 1.0 表示完全不透明。透明度为 0.0 表示完全透明（即不可见）。

值为 1.0 和 0.0 时会走快速路径进行绘制。其他值则需要将该 sliver 子组件绘制到一个中间缓冲区中，开销较大。
