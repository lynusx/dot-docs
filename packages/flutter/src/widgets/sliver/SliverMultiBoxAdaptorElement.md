---
title: SliverMultiBoxAdaptorElement
slug: SliverMultiBoxAdaptorElement-class
---

一个为 [SliverMultiBoxAdaptorWidget] 懒加载构建子组件的元素（Element）。

实现了 [RenderSliverBoxChildManager]，使该元素能够管理 [RenderSliverMultiBoxAdaptor] 各子类的子组件。

## 构造函数

### new

```dart
SliverMultiBoxAdaptorElement(
  Widget widget, {
  bool replaceMovedChildren = false,
})
```

创建一个为给定组件懒加载构建子组件的元素。

如果 `replaceMovedChildren` 设置为 true，会主动为之前被某个已移动到新索引的子组件占用的索引位置扩容（inflate）出一个新的子组件。被移动子组件的布局偏移量会被复制给这个新的子组件。对于在 [RenderObject.performLayout] 过程中依赖现有子组件布局偏移量的渲染对象（RenderObject），应将此项设置为 true（例如 [RenderSliverList]）。对于在计算子组件布局偏移量时无需查看现有子组件布局偏移量的渲染对象，应将此项设置为 false（例如 [RenderSliverFixedExtentList]），以避免扩容出不必要的子组件。
