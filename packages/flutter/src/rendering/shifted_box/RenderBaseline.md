---
title: RenderBaseline
slug: RenderBaseline-class
---

将子组件向下移动，使子组件的基线（或在子组件没有基线时，其底部）位于此盒子顶部下方 [baseline] 个逻辑像素处，然后调整此盒子的尺寸以容纳该子组件。

如果 [baseline] 小于从子组件顶部到其基线的距离，则子组件会从盒子顶部溢出。这通常是不理想的，尤其是子组件溢出的那部分在执行命中测试时将无法被找到，导致用户无法与该部分子组件进行交互。

此盒子的尺寸调整方式会使其底部与子组件的底部重合。这意味着如果此盒子将子组件向下移动，那么此盒子顶部与子组件顶部之间会存在间隙，但子组件底部与此盒子底部之间永远不会存在间隙。

## 构造函数

### new

```dart
RenderBaseline({
  RenderBox? child,
  required double baseline,
  required TextBaseline baselineType,
})
```

创建一个 [RenderBaseline] 对象。

## 实例属性

### baseline

无设置器（setter）
从此盒子顶部到放置子组件基线位置之间的逻辑像素数。

### baselineType

无设置器（setter）
用于定位子组件的基线类型。
