---
title: SliverOverlapInjector
slug: SliverOverlapInjector-class
---

一个 sliver，其几何信息基于存储在 [SliverOverlapAbsorberHandle] 中的值确定。

[SliverOverlapAbsorber] 必须是共同祖先 [Viewport] 中较早的后代节点，这样才能保证在某一帧中它总是先于 [SliverOverlapInjector] 完成布局。

另请参阅：

- [NestedScrollView]：使用 [SliverOverlapAbsorber] 来对齐其子级，其文档中展示了该类的使用示例。

## 构造函数

### new

```dart
const SliverOverlapInjector({
  Key? key,
  required SliverOverlapAbsorberHandle handle,
  Widget? sliver,
})
```

创建一个高度等于给定 [handle] 的布局范围值的 sliver。

## 实例属性

### handle

提供给该 injector 数据的 [SliverOverlapAbsorber] 所对应的 handle。

这应该是一个由 [SliverOverlapAbsorber] 和 [NestedScrollViewViewport] 所拥有的 handle。
