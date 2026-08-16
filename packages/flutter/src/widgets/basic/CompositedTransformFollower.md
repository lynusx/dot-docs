---
title: CompositedTransformFollower
slug: CompositedTransformFollower-class
---

一个跟随 [CompositedTransformTarget] 的组件。

当该组件在合成阶段（compositing phase，紧随绘制阶段之后，具体见 [WidgetsBinding.drawFrame] 的说明）中被合成时，会应用一个变换，使关联的 [CompositedTransformTarget] 的 [targetAnchor] 与该组件的 [followerAnchor] 对齐。这两个锚点将具有相同的全局坐标，除非 [offset] 不是 [Offset.zero]，在这种情况下，[followerAnchor] 会在关联的 [CompositedTransformTarget] 的坐标空间中偏移 [offset]。

作为 [link] 使用的 [LayerLink] 对象，必须与提供给匹配的 [CompositedTransformTarget] 的对象是同一个对象。

[CompositedTransformTarget] 在绘制顺序上必须早于这个 [CompositedTransformFollower]。

只有当目标位置位于该组件父组件认为可命中的区域内时，对该组件后代的命中测试才会生效。如果父组件覆盖了整个屏幕，这一点很容易满足，因此该组件通常被用作应用级 [Overlay]（例如由 [MaterialApp] 组件的 [Navigator] 创建的那种）中某个 [OverlayEntry] 的根组件。

{@template flutter.widgets.CompositedTransformFollower.overlayPortal}
[CompositedTransformFollower] 和 [CompositedTransformTarget] 与 [OverlayPortal.overlayChildLayoutBuilder] 不兼容，因此不能一起使用。请考虑改用 [OverlayPortal.overlayChildLayoutBuilder]。
{@endtemplate}

另请参阅：

- [CompositedTransformTarget]，该组件可以跟随的目标组件。
- [FollowerLayer]，实现该组件逻辑的图层。
- [Transform]，它会为子组件应用任意的变换。
- [OverlayPortal.overlayChildLayoutBuilder]，它能实现类似的目标跟随效果，还允许根据目标的大小和位置动态调整跟随者的大小和位置。

## 构造函数

### new

```dart
const CompositedTransformFollower({
  Key? key,
  required LayerLink link,
  bool showWhenUnlinked = true,
  Offset offset = Offset.zero,
  Alignment targetAnchor = Alignment.topLeft,
  Alignment followerAnchor = Alignment.topLeft,
  Widget? child,
})
```

创建一个合成变换目标组件。

如果 [link] 属性也被提供给了某个 [CompositedTransformTarget]，那么该组件在绘制顺序上必须更靠前。

[showWhenUnlinked] 和 [offset] 属性也不能为 null。

## 实例属性

### followerAnchor

该组件上的锚点，它将与关联的 [CompositedTransformTarget] 的 [targetAnchor] 对齐。

{@macro flutter.widgets.CompositedTransformFollower.targetAnchor}

默认为 [Alignment.topLeft]。

### link

将此 [CompositedTransformFollower] 与某个 [CompositedTransformTarget] 连接起来的链接对象。

### offset

应用于关联的 [CompositedTransformTarget] 的 [targetAnchor] 的额外偏移量，用以得到该组件的 [followerAnchor] 位置。

### showWhenUnlinked

当没有与相同 [link] 对应的 [CompositedTransformTarget] 时，是否显示该组件的内容。

当该组件处于关联状态时，其子组件会被定位为与关联的 [CompositedTransformTarget] 具有相同的全局位置。

当该组件未处于关联状态时：如果 [showWhenUnlinked] 为 true，子组件可见且不会重新定位；如果为 false，则子组件会被隐藏。

### targetAnchor

关联的 [CompositedTransformTarget] 上的锚点，[followerAnchor] 将与其对齐。

{@template flutter.widgets.CompositedTransformFollower.targetAnchor}
例如，当 [targetAnchor] 和 [followerAnchor] 都是 [Alignment.topLeft] 时，该组件会与关联的 [CompositedTransformTarget] 左上对齐。当 [targetAnchor] 为 [Alignment.bottomLeft] 且 [followerAnchor] 为 [Alignment.topLeft] 时，该组件会与关联的 [CompositedTransformTarget] 左对齐，且其上边缘会与该 [CompositedTransformTarget] 的下边缘对齐。
{@endtemplate}

默认为 [Alignment.topLeft]。
