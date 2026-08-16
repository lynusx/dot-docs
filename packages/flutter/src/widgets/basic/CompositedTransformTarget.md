---
title: CompositedTransformTarget
slug: CompositedTransformTarget-class
---

一个可以被 [CompositedTransformFollower] 作为目标的组件。

当该组件在合成阶段（compositing phase，紧随绘制阶段之后，具体见 [WidgetsBinding.drawFrame] 的说明）中被合成时，会更新 [link] 对象，使得任何在同一帧中随后被合成、且被指定了相同 [LayerLink] 的 [CompositedTransformFollower] 组件，都能将自身定位在同一屏幕位置。

一个 [CompositedTransformTarget] 可以被多个 [CompositedTransformFollower] 组件跟随。

[CompositedTransformTarget] 在绘制顺序上必须早于任何与之关联的 [CompositedTransformFollower]。

{@macro flutter.widgets.CompositedTransformFollower.overlayPortal}

另请参阅：

- [CompositedTransformFollower]，可以以该组件为目标的组件。
- [LeaderLayer]，实现该组件逻辑的图层。
- [OverlayPortal.overlayChildLayoutBuilder]，它能实现类似的目标跟随效果，还允许根据目标的大小和位置动态调整跟随者的大小和位置。

## 构造函数

### new

```dart
const CompositedTransformTarget({
  Key? key,
  required LayerLink link,
  Widget? child,
})
```

创建一个合成变换目标组件。

[link] 属性当前不能被组件树中任何其他 [CompositedTransformTarget] 对象使用。

## 实例属性

### link

将此 [CompositedTransformTarget] 与一个或多个 [CompositedTransformFollower] 连接起来的链接对象。

该链接不能与另一个同时也在被绘制的 [CompositedTransformTarget] 关联。
