---
title: UiKitView
slug: UiKitView-class
---

Embeds an iOS view in the Widget hierarchy.

Embedding iOS views is an expensive operation and should be avoided when a Flutter equivalent is possible.

{@macro flutter.widgets.AndroidView.layout}

{@macro flutter.widgets.AndroidView.gestures}

{@macro flutter.widgets.AndroidView.lifetime}

Construction of UIViews is done asynchronously, before the UIView is ready this widget paints nothing while maintaining the same layout constraints.

Clipping operations on a UiKitView can result slow performance. If a conic path clipping is applied to a UIKitView, a quad path is used to approximate the clip due to limitation of Quartz.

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

Creates a widget that embeds an iOS view.

{@macro flutter.widgets.AndroidView.constructorArgs}

## 实例属性

### gestureBlockingPolicy
The gesture blocking policy that controls touch and gesture blocking behaviors.

