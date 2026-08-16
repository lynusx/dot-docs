---
title: ListBody
slug: ListBody-class
---

一个沿给定轴依次排列其子组件、并强制它们在另一个轴上与父组件维度一致的组件。

该组件很少直接使用。可以考虑改用 [ListView]（它将类似的布局算法与滚动行为结合在一起），或者 [Column]（它能让你更灵活地控制一组盒子的垂直布局）。

另请参阅：

- [RenderListBody]，它实现了这个布局算法，其文档描述了其中的一些细节。
- [SingleChildScrollView]，有时会与 [ListBody] 搭配使用，使内容可以滚动。
- [Column] 和 [Row]，它们实现了这个布局算法的一个更精细的版本（代价是效率略低一些）。
- [ListView]，它实现了这个布局算法的一个高效可滚动版本。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const ListBody({
  Key? key,
  Axis mainAxis = Axis.vertical,
  bool reverse = false,
  List<Widget> children,
})
```

创建一个沿给定轴依次排列其子组件的布局组件。

默认情况下，[mainAxis] 为 [Axis.vertical]。

## 实例属性

### mainAxis

用作主轴的方向。

### reverse

该 list body 是否按阅读方向排列子组件。

例如，如果阅读方向是从左到右，且 [mainAxis] 为 [Axis.horizontal]，那么当 [reverse] 为 false 时，list body 会从左到右排列子组件；当 [reverse] 为 true 时，则从右到左排列。

类似地，如果 [mainAxis] 为 [Axis.vertical]，那么当 [reverse] 为 false 时，从上到下排列；当 [reverse] 为 true 时，则从下到上排列。

默认为 false。
