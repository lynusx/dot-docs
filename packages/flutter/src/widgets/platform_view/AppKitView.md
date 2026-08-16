---
title: AppKitView
slug: AppKitView-class
---

包含一个 macOS AppKit view 的组件。

嵌入 macOS view 是一项开销较大的操作，如果有 Flutter 等效方案，应尽量避免使用。

平台视图的生命周期与此组件的 [State] 对象的生命周期相同。当 [State] 被销毁时，平台视图（以及相关辅助资源）会被惰性释放（部分资源会立即释放，部分则由平台的垃圾回收器释放）。当组件从组件树中移除、或在组件树内被移动时，有状态组件的 State 会被销毁。如果该有状态组件带有 key，且只是相对于其兄弟节点移动了位置，或者它带有 [GlobalKey] 并在组件树内被移动，则不会被销毁。

AppKitView 的构造是异步完成的，在底层的 NSView 就绪之前，此组件不会绘制任何内容，但会保持相同的布局约束。

## 构造函数

### new

```dart
const AppKitView({
  Key? key,
  required String viewType,
  PlatformViewCreatedCallback? onPlatformViewCreated,
  PlatformViewHitTestBehavior hitTestBehavior =
      PlatformViewHitTestBehavior.opaque,
  TextDirection? layoutDirection,
  dynamic creationParams,
  MessageCodec<dynamic>? creationParamsCodec,
  Set<Factory<OneSequenceGestureRecognizer>>? gestureRecognizers,
})
```

创建一个嵌入 macOS AppKit NSView 的组件。
