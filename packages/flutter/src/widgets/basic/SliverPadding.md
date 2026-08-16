---
title: SliverPadding
slug: SliverPadding-class
---

一个为另一个 sliver 的每一侧施加内边距的 sliver。

Sliver 是一类特殊用途的组件，可以通过 [CustomScrollView] 组合使用来创建自定义滚动效果。[SliverPadding] 是一个基础 sliver，它通过在每一侧施加内边距，将另一个 sliver 向内收缩。

{@macro flutter.rendering.RenderSliverEdgeInsetsPadding}

另请参阅：

- [CustomScrollView]，显示一个可滚动的 sliver 列表。
- [Padding]，该组件对应的 box 版本。

## 构造函数

### new

```dart
const SliverPadding({
  Key? key,
  required EdgeInsetsGeometry padding,
  Widget? sliver,
})
```

创建一个为另一个 sliver 的每一侧施加内边距的 sliver。

## 实例属性

### padding

用于向内收缩子 sliver 的空间大小。
