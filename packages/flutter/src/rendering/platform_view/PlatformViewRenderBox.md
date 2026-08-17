---
title: PlatformViewRenderBox
slug: PlatformViewRenderBox-class
---

用于嵌入平台视图的渲染对象。

[PlatformViewRenderBox] 通过添加一个 [PlatformViewLayer] 层来呈现平台视图，将其与手势竞技场（gesture arena）系统集成，并将相关的语义节点添加到语义树中。

## 构造函数

### new

```dart
PlatformViewRenderBox({
  required PlatformViewController controller,
  required PlatformViewHitTestBehavior hitTestBehavior,
  required Set<Factory<OneSequenceGestureRecognizer>> gestureRecognizers,
})
```

为 [PlatformViewSurface] 创建一个渲染对象。

## 实例属性

### controller

无设置器（setter）
此渲染对象的控制器。

### controller

将此值设置为新值将导致重绘。

## 实例方法

### updateGestureRecognizers

```dart
void updateGestureRecognizers(
  Set<Factory<OneSequenceGestureRecognizer>> gestureRecognizers,
)
```

{@template flutter.rendering.PlatformViewRenderBox.updateGestureRecognizers}
更新应转发给平台视图的手势。

由该集合中的工厂创建的手势识别器，会参与渲染盒（render box）上每个按下的指针所对应的手势竞技场。如果该列表中的任何一个识别器赢得了手势竞技场，那么从指针按下事件开始的整个指针事件序列都将被派发给 Android 视图。

`gestureRecognizers` 属性中不得包含多个具有相同 [Factory.type] 的工厂。

如果新设置的手势识别器工厂集合与当前集合具有相同的 [Factory.type]，则设置操作不会产生任何效果，因为这些工厂的构造函数早已针对之前的集合被调用过。
{@endtemplate}

当手势识别器集合发生变化时，`PlatformView` 参与的任何活跃手势竞技场都会被拒绝。
