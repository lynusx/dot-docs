---
title: PlatformViewSurface
slug: PlatformViewSurface-class
---

将一个平台视图与 Flutter 的合成器（compositor）、触摸和语义（semantics）子系统集成在一起。

合成器的集成是通过向图层树中添加一个 [PlatformViewLayer] 来完成的。并非所有平台都支持 [PlatformViewSurface]（例如在 Android 上，平台视图可以通过 [TextureLayer] 或 [AndroidViewSurface] 来合成）。自定义的 Flutter 嵌入器可以通过实现 SystemCompositor 来支持 [PlatformViewLayer]。

此组件会填充所有可用空间，此对象的父级必须提供有界的布局约束。

如果关联的平台视图尚未创建，[PlatformViewSurface] 不会绘制任何内容。

另请参阅：

- [AndroidView]：使用 [TextureLayer] 在组件层级中嵌入一个 Android 平台视图。
- [UiKitView]：在组件层级中嵌入一个 iOS 平台视图。

## 构造函数

### new

```dart
const PlatformViewSurface({
  Key? key,
  required PlatformViewController controller,
  required PlatformViewHitTestBehavior hitTestBehavior,
  required Set<Factory<OneSequenceGestureRecognizer>> gestureRecognizers,
})
```

构造一个 [PlatformViewSurface]。

## 实例属性

### controller

由此 [PlatformViewSurface] 集成的平台视图的控制器。

[PlatformViewController] 用于把触摸事件分发给平台视图。[PlatformViewController.viewId] 用于标识由此组件绘制内容的平台视图。

### gestureRecognizers

应转发给 PlatformView 的手势。

{@macro flutter.widgets.AndroidView.gestureRecognizers.descHead}

例如，在以下设置中，垂直方向的拖动手势不会被分发给平台视图，因为该垂直拖动手势已被父级 [GestureDetector] 认领。

```dart
GestureDetector(
  onVerticalDragStart: (DragStartDetails details) { },
  child: PlatformViewSurface(
    gestureRecognizers: const <Factory<OneSequenceGestureRecognizer>>{},
    controller: _controller,
    hitTestBehavior: PlatformViewHitTestBehavior.opaque,
  ),
)
```

要让 [PlatformViewSurface] 能够认领垂直拖动手势，可以在 [gestureRecognizers] 中传入一个垂直拖动手势识别器工厂，例如：

```dart
GestureDetector(
  onVerticalDragStart: (DragStartDetails details) { },
  child: SizedBox(
    width: 200.0,
    height: 100.0,
    child: PlatformViewSurface(
      gestureRecognizers: <Factory<OneSequenceGestureRecognizer>>{
        Factory<OneSequenceGestureRecognizer>(
          () => EagerGestureRecognizer(),
        ),
      },
      controller: _controller,
      hitTestBehavior: PlatformViewHitTestBehavior.opaque,
    ),
  ),
)
```

{@macro flutter.widgets.AndroidView.gestureRecognizers.descFoot}

### hitTestBehavior

{@macro flutter.widgets.AndroidView.hitTestBehavior}
