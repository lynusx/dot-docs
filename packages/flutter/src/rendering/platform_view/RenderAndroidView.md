---
title: RenderAndroidView
slug: RenderAndroidView-class
---

用于 Android 视图的渲染对象。

需要 Android API level 23 或更高版本。

[RenderAndroidView] 负责对 Android [View](https://developer.android.com/reference/android/view/View) 进行尺寸调整、显示，以及向其传递触摸事件。

{@template flutter.rendering.RenderAndroidView.layout}
此渲染对象的布局行为是填充所有可用空间，因此该对象的父对象必须提供有界的布局约束。
{@endtemplate}

{@template flutter.rendering.RenderAndroidView.gestures}
此渲染对象会参与 Flutter 的手势竞技场（gesture arena），当且仅当它赢得竞技场时才会将触摸事件派发给平台视图。可以通过 `gestureRecognizers` 构造函数参数中的工厂，或调用 `updateGestureRecognizers` 来指定应派发给平台视图的特定手势。如果手势识别器集合为空，则当且仅当该手势未被任何其他手势识别器认领时，才会将其派发给平台视图。
{@endtemplate}

另请参阅：

- [AndroidView]，用于显示 Android 视图的组件。
- [PlatformViewsService]，用于控制平台视图的服务。

## 构造函数

### new

```dart
RenderAndroidView({
  required AndroidViewController viewController,
  required PlatformViewHitTestBehavior hitTestBehavior,
  required Set<Factory<OneSequenceGestureRecognizer>> gestureRecognizers,
  Clip clipBehavior = Clip.hardEdge,
})
```

为 Android 视图创建一个渲染对象。

## 实例属性

### clipBehavior

无设置器（setter）
{@macro flutter.material.Material.clipBehavior}

默认值为 [Clip.hardEdge]。

### controller

override
无设置器（setter）
与此渲染对象关联的 Android 视图所对应的 Android 视图控制器。

### controller

override
设置一个新的 Android 视图控制器。
