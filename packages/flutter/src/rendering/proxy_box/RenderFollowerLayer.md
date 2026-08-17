---
title: RenderFollowerLayer
slug: RenderFollowerLayer-class
---

对子级进行变换，使其原点相对于持有相同 [LayerLink] 的 [RenderLeaderLayer] 的原点偏移 [offset]。

对应的 [RenderLeaderLayer] 在绘制顺序中必须更靠前。

对此渲染对象后代的命中测试只有在目标位置位于该渲染对象父级认为可命中的盒子范围内时才有效。

另请参阅：

- [CompositedTransformFollower]，对应的组件。
- [FollowerLayer]，此渲染对象创建的图层。

## 构造函数

### new

```dart
RenderFollowerLayer({
  required LayerLink link,
  bool showWhenUnlinked = true,
  Offset offset = Offset.zero,
  Alignment leaderAnchor = Alignment.topLeft,
  Alignment followerAnchor = Alignment.topLeft,
  RenderBox? child,
})
```

创建一个使用 [FollowerLayer] 的渲染对象。

## 实例属性

### followerAnchor

no setter
此 [RenderFollowerLayer] 上的锚点，该锚点将与关联的 [RenderLeaderLayer] 上的 [followerAnchor] 对齐。

{@macro flutter.rendering.RenderFollowerLayer.leaderAnchor}

默认为 [Alignment.topLeft]。

### layer

override
no setter
上次绘制时创建的图层。

### leaderAnchor

no setter
关联的 [RenderLeaderLayer] 上的锚点，[followerAnchor] 将与之对齐。

{@template flutter.rendering.RenderFollowerLayer.leaderAnchor}
例如，当 [leaderAnchor] 和 [followerAnchor] 都是 [Alignment.topLeft] 时，此 [RenderFollowerLayer] 会与关联的 [RenderLeaderLayer] 左上对齐。当 [leaderAnchor] 是 [Alignment.bottomLeft]、[followerAnchor] 是 [Alignment.topLeft] 时，此 [RenderFollowerLayer] 会与关联的 [RenderLeaderLayer] 左对齐，且其顶边会与 [RenderLeaderLayer] 的底边对齐。
{@endtemplate}

默认为 [Alignment.topLeft]。

### link

no setter
将此 [RenderFollowerLayer] 与绘制顺序中更靠前的某个 [RenderLeaderLayer] 相连接的链接对象。

### offset

no setter
应用于关联 [RenderLeaderLayer] 原点的偏移量，用以得出此渲染对象的原点。

### showWhenUnlinked

no setter
当没有持有相同 [link] 的对应 [RenderLeaderLayer] 时，是否显示此渲染对象的内容。

当此渲染对象已关联时，其子级会被定位到与关联的 [RenderLeaderLayer] 相同的全局位置。

当此渲染对象未关联时：如果 [showWhenUnlinked] 为 true，子级可见且不会被重新定位；如果为 false，则子级会被隐藏，其命中测试也会被禁用。

## 实例方法

### getCurrentTransform

```dart
Matrix4 getCurrentTransform()
```

返回上一次合成阶段所使用的变换（如果有的话）。

如果 [FollowerLayer] 尚未创建、从未被合成，或无法确定该变换（参见 [FollowerLayer.getLastTransform]），此方法返回单位矩阵（参见 [Matrix4.identity]）。
