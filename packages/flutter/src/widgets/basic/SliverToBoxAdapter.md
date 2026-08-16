---
title: SliverToBoxAdapter
slug: SliverToBoxAdapter-class
---

一个包含单个 box 组件的 sliver。

Sliver 是一类特殊用途的组件，可以通过 [CustomScrollView] 组合使用来创建自定义滚动效果。[SliverToBoxAdapter] 是一个基础 sliver，它搭建了一座通往常规 box 类组件的桥梁。

_要了解更多关于 sliver 的内容，请参阅 [CustomScrollView.slivers]。_

如果要在 [CustomScrollView] 中显示多个 box 组件，与其使用多个 [SliverToBoxAdapter] 组件，不如考虑使用 [SliverList]、[SliverFixedExtentList]、[SliverPrototypeExtentList] 或 [SliverGrid]，它们的效率更高，因为它们只会实例化那些通过滚动视图的视口实际可见的子组件。

另请参阅：

- [CustomScrollView]，显示一个可滚动的 sliver 列表。
- [SliverList]，以线性数组的形式显示多个 box 组件。
- [SliverFixedExtentList]，以线性数组的形式显示多个主轴方向尺寸相同的 box 组件。
- [SliverPrototypeExtentList]，以线性数组的形式显示多个主轴方向尺寸与某个原型条目相同的 box 组件。
- [SliverGrid]，在任意位置显示多个 box 组件。

## 构造函数

### new

```dart
const SliverToBoxAdapter({Key? key, Widget? child})
```

创建一个包含单个 box 组件的 sliver。
