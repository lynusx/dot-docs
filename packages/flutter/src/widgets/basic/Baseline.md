---
title: Baseline
slug: Baseline-class
---

一个根据子组件基线来定位子组件的组件。

该组件会将子组件向下偏移，使子组件的基线（如果子组件没有基线，则为其底部）位于该盒子顶部下方 [baseline] 个逻辑像素处，然后调整这个盒子的大小以容纳子组件。如果 [baseline] 小于子组件顶部到子组件基线的距离，则子组件改为顶部对齐。

{@youtube 560 315 https://www.youtube.com/watch?v=8ZaFk0yvNlI}

另请参阅：

- [Align]，一个在自身范围内对齐其子组件、并可选择根据子组件大小调整自身大小的组件。
- [Center]，一个将子组件在自身范围内居中的组件。
- [布局组件目录](https://flutter.dev/widgets/layout/)。

## 构造函数

### new

```dart
const Baseline({
  Key? key,
  required double baseline,
  required TextBaseline baselineType,
  Widget? child,
})
```

创建一个根据子组件基线来定位子组件的组件。

## 实例属性

### baseline

从该盒子顶部起，用于定位子组件基线的逻辑像素数。

### baselineType

用于定位子组件的基线类型。
