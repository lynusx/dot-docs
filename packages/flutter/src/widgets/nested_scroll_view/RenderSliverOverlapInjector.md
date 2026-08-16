---
title: RenderSliverOverlapInjector
slug: RenderSliverOverlapInjector-class
---

一个 sliver，其几何信息基于存储在 [SliverOverlapAbsorberHandle] 中的值确定。

[RenderSliverOverlapAbsorber] 必须是共同祖先 [RenderViewport]（很可能是一个 [RenderNestedScrollViewViewport]）中较早的后代节点，这样才能保证在某一帧中它总是先于 [RenderSliverOverlapInjector] 完成布局。

## 构造函数

### new

```dart
RenderSliverOverlapInjector({required SliverOverlapAbsorberHandle handle})
```

创建一个高度等于给定 [handle] 的范围值的 sliver。

## 实例属性

### handle

无 setter
指定该渲染对象所注入间隙宽度的对象。

这应该是一个由 [RenderSliverOverlapAbsorber] 和 [RenderNestedScrollViewViewport] 所拥有的 handle。
