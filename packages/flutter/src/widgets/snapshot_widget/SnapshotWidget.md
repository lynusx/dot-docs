---
title: SnapshotWidget
slug: SnapshotWidget-class
---

一个可以将其子组件替换为该子组件快照版本的组件。

快照是所有子组件图形和图层的一份静态表示，以纹理为后端存储，并保存为一个 [ui.Image]。

该组件适用于执行本会比较耗费性能、或无法依赖光栅缓存（raster caching）的短时动画。例如，缩放和倾斜动画在复杂子组件上执行时往往开销较大，模糊效果同样如此。对于一段短时动画，可以先将包含这些高开销效果的组件替换为其自身的快照，再对该快照进行操作。

例如，Android Q 的 [ZoomPageTransitionsBuilder] 会为前进和进入的路由使用快照组件，以避免高开销的缩放动画，这同时也会带来暂时暂停页面上任何动画的效果。

一般来说，如果用户期望子组件持续播放动画或保持响应（例如无限循环的动画），就不应在这类场合使用该组件。

需要注意的事项：

- 平台视图（platform view）的内容无法被快照组件捕获。如果遇到平台视图，快照组件会根据 [SnapshotMode] 决定如何渲染其子组件。该模式默认值为 [SnapshotMode.normal]，遇到平台视图时会抛出异常。

- 在 Flutter 的 CanvasKit 后端上，由于 UI 与引擎共享同一个线程，使用该组件可能会导致性能下降。

## 构造函数

### new

```dart
const SnapshotWidget({
  Key? key,
  SnapshotMode mode = SnapshotMode.normal,
  SnapshotPainter painter = const _DefaultSnapshotPainter(),
  bool autoresize = false,
  required SnapshotController controller,
  required Widget? child,
})
```

创建一个新的 [SnapshotWidget]。

[controller] 和 [child] 参数都是必需的。

## 实例属性

### autoresize

渲染对象的大小发生变化时，是否应自动重新生成快照。

默认值为 false。

### controller

决定何时以快照形式显示子组件的控制器。

### mode

用于控制该快照组件如何决定绘制其子组件的配置项。

默认值为 [SnapshotMode.normal]，遇到平台视图或纹理视图时会抛出错误。

更多信息请参阅 [SnapshotMode]。

### painter

用于绘制子组件快照或子组件本身的画笔（painter）。
