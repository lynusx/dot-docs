---
title: AndroidViewSurface
slug: AndroidViewSurface-class
---

将一个 Android view 与 Flutter 的合成器（compositor）、触摸和语义（semantics）子系统集成在一起。

合成器的集成是通过向图层树中添加一个 [TextureLayer] 来完成的。

此对象的父级必须提供有界的布局约束。

如果关联的平台视图尚未创建，[AndroidViewSurface] 不会绘制任何内容。

在可能的情况下，建议直接使用 [AndroidView]，因为它比 [AndroidViewSurface] 需要更少的样板代码，且在性能或其他方面没有差异。

另请参阅：

- [AndroidView]：在组件层级中嵌入一个 Android 平台视图。
- [UiKitView]：在组件层级中嵌入一个 iOS 平台视图。

## 构造函数

### new

```dart
const AndroidViewSurface({
  Key? key,
  required AndroidViewController controller,
  required PlatformViewHitTestBehavior hitTestBehavior,
  required Set<Factory<OneSequenceGestureRecognizer>> gestureRecognizers,
})
```

构造一个 `AndroidPlatformViewSurface`。

## 实例属性

### controller

由此 [AndroidViewSurface] 集成的平台视图的控制器。

详见 [PlatformViewSurface.controller]。

### gestureRecognizers

应转发给 PlatformView 的手势。

详见 [PlatformViewSurface.gestureRecognizers]。

### hitTestBehavior

{@macro flutter.widgets.AndroidView.hitTestBehavior}
