---
title: FollowerLayer
slug: FollowerLayer-class
---

一个组合图层（composited layer），为其子节点应用一个变换矩阵，使它们的位置与某个 [LeaderLayer] 相匹配。

如果此图层的任何祖先节点具有退化矩阵（degenerate matrix，例如缩放系数为零），那么 [FollowerLayer] 将无法把其子节点变换到 [LeaderLayer] 的坐标空间中。

可以提供 [linkedOffset] 属性，进一步使子图层相对领导者图层（leader layer）产生偏移，例如子节点需要与被链接的图层保持一定距离跟随，而不是直接重叠。

## 构造函数

### new

```dart
FollowerLayer({
  required LayerLink link,
  bool? showWhenUnlinked = true,
  Offset? unlinkedOffset = Offset.zero,
  Offset? linkedOffset = Offset.zero,
})
```

创建一个跟随者图层（follower layer）。

在合成管线的合成阶段之前，[unlinkedOffset]、[linkedOffset] 和 [showWhenUnlinked] 属性必须非空。

## 实例属性

### alwaysNeedsAddToScene

override
no setter
{@template flutter.rendering.FollowerLayer.alwaysNeedsAddToScene}
这会禁用保留渲染（retained rendering）。

[FollowerLayer] 会复制来自某个 [LeaderLayer] 的变化，而该领导者图层可能位于图层树中的任意位置，并且它的变化不会通知到跟随者图层。因此我们必须总是调用跟随者图层的 [addToScene]。而要调用跟随者图层的 [addToScene]，就必须先调用领导者图层的 [addToScene]，所以领导者图层也必须被视为 [alwaysNeedsAddToScene]。
{@endtemplate}

### link

到 [LeaderLayer] 的链接。

应该向图层树中位置更靠前的某个 [LeaderLayer] 提供同一个对象。当此图层被合成时，会应用一个变换，将其子节点移动到与该 [LeaderLayer] 相匹配的位置。

### linkedOffset

当此图层链接到某个 [LeaderLayer] 时使用的偏移量，即从领导者图层的原点到子图层原点的偏移。

修改此属性后，必须显式地重新合成场景（详见 [Layer] 中的说明）。

在合成管线的合成阶段之前，[linkedOffset] 属性必须非空。

另请参阅：

- [unlinkedOffset]，用于此图层未链接的情况。

### showWhenUnlinked

当 [link] 未指向任何 [LeaderLayer] 时，是否显示此图层的内容。

当此图层已链接时，子图层的位置会被设置为与被链接的 [LeaderLayer] 具有相同的全局位置。

当此图层未链接时：如果 [showWhenUnlinked] 为 true，子节点的位置就如同 [FollowerLayer] 是一个 [ContainerLayer] 一样；如果为 false，则子节点会被隐藏。

在合成管线的合成阶段之前，[showWhenUnlinked] 属性必须非空。

### unlinkedOffset

当此图层未链接到任何 [LeaderLayer] 时使用的偏移量，即在父级坐标系中相对父节点的偏移。

修改此属性后，必须显式地重新合成场景（详见 [Layer] 中的说明）。

在合成管线的合成阶段之前，[unlinkedOffset] 属性必须非空。

另请参阅：

- [linkedOffset]，用于图层已链接的情况。

## 实例方法

### getLastTransform

```dart
Matrix4? getLastTransform()
```

上一次合成阶段所使用的变换。

如果 [link] 未链接到任何 [LeaderLayer]，或者此图层被应用了退化矩阵，则此值为空。

每次调用此方法时都会返回一个新的 [Matrix4] 实例。
