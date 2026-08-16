---
title: UiKitView
slug: UiKitView-class
---

在组件层级中嵌入一个 iOS view。

嵌入 iOS view 是一项开销较大的操作，如果有 Flutter 等效方案，应尽量避免使用。

{@macro flutter.widgets.AndroidView.layout}

{@macro flutter.widgets.AndroidView.gestures}

{@macro flutter.widgets.AndroidView.lifetime}

UIView 的构造是异步完成的，在 UIView 就绪之前，此组件不会绘制任何内容，但会保持相同的布局约束。

在 UiKitView 上进行裁剪操作可能导致性能下降。如果对 UIKitView 应用了圆锥曲线路径（conic path）裁剪，由于 Quartz 的限制，会使用四次曲线路径（quad path）来近似该裁剪效果。

## 构造函数

### new

```dart
const UiKitView({
  Key? key,
  required String viewType,
  UiKitViewGestureBlockingPolicy gestureBlockingPolicy =
      UiKitViewGestureBlockingPolicy.fallbackToPluginDefault,
  PlatformViewCreatedCallback? onPlatformViewCreated,
  PlatformViewHitTestBehavior hitTestBehavior =
      PlatformViewHitTestBehavior.opaque,
  TextDirection? layoutDirection,
  dynamic creationParams,
  MessageCodec<dynamic>? creationParamsCodec,
  Set<Factory<OneSequenceGestureRecognizer>>? gestureRecognizers,
})
```

创建一个嵌入 iOS view 的组件。

{@macro flutter.widgets.AndroidView.constructorArgs}

## 实例属性

### gestureBlockingPolicy

控制触摸和手势阻塞行为的手势阻塞策略。
