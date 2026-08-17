---
title: OpacityLayer
slug: OpacityLayer-class
---

一个组合图层（composited layer），使其子节点部分透明。

调试时，将 [debugDisableOpacityLayers] 设为 true 会使此图层被跳过（直接替换为其子节点）。这有助于排查性能问题的成因。

尽量避免使用不含任何子节点的 [OpacityLayer]。如果可能，移除该图层以节省一些树遍历开销。

## 构造函数

### new

```dart
OpacityLayer({int? alpha, Offset offset})
```

创建一个不透明度图层。

在合成管线的合成阶段之前，[alpha] 属性必须非空。

## 实例属性

### alpha

no setter
要与 alpha 通道相乘的数值。

不透明度以 0 到 255 之间的整数表示，其中 0 表示完全透明，255 表示完全不透明。

修改此属性后，必须显式地重新合成场景（详见 [Layer] 中的说明）。
