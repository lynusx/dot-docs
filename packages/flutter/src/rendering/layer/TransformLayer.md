---
title: TransformLayer
slug: TransformLayer-class
---

一个将给定变换矩阵应用于其子级的组合图层。

此类继承自 [OffsetLayer]，因此它是可以用作 [RenderObject] 层级结构根节点的图层之一。

## 构造函数

### new

```dart
TransformLayer({Matrix4? transform, Offset offset})
```

创建一个变换图层。

在流水线的合成阶段之前，[transform] 和 [offset] 属性都不能为 null。

## 实例属性

### transform

no setter
要应用的矩阵。

此属性发生变化后，必须显式地重新合成场景（如 [Layer] 中所述）。

如果 [transform] 和 [offset] 均被设置，此变换会先于 [offset] 应用。

在流水线的合成阶段之前，[transform] 属性不能为 null。
