---
title: LeaderLayer
slug: LeaderLayer-class
---

一个组合图层（composited layer），可以被某个 [FollowerLayer] 跟随。

此图层会将累积的偏移量归并为一个变换，并在 [addToScene]/[addChildrenToScene] 方法中向其子图层传递 [Offset.zero]，从而使 [applyTransform] 能够可靠地工作。

## 构造函数

### new

```dart
LeaderLayer({required LayerLink link, Offset offset = Offset.zero})
```

创建一个领导者图层（leader layer）。

同一时刻，不能将 [link] 属性提供给其他任何同时 [attached] 到图层树上的 [LeaderLayer] 图层。

在合成管线的合成阶段之前，[offset] 属性必须非空。

## 实例属性

### link

no setter
此图层应向其注册的对象。

链接会在此图层被 [attach] 时建立，并在此图层被 [detach] 时清除。

### offset

no setter
在父级坐标系中相对父节点的偏移量。

修改此属性后，必须显式地重新合成场景（详见 [Layer] 中的说明）。

在合成管线的合成阶段之前，[offset] 属性必须非空。

## 实例方法

### applyTransform

```dart
void applyTransform(Layer? child, Matrix4 transform)
```

override
将合成给定子节点时会应用的变换，应用到给定的矩阵上。

详情请参阅 [ContainerLayer.applyTransform]。

`child` 参数可以为空，因为同一个变换会应用于所有子节点。
