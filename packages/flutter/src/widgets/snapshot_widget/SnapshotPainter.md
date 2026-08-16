---
title: SnapshotPainter
slug: SnapshotPainter-class
---

一个画笔（painter），用于绘制快照，或绘制将被制成快照的那些子组件。

该画笔可以调用 [notifyListeners]，使 [SnapshotWidget] 重新绘制（复用同一份光栅图）。这样便可以在不重新生成子组件快照的情况下执行动画。对于某些会改变缩放或透视的变换（例如旋转），这种方式比在组件层级执行同样的动画要快得多。

默认情况下，[SnapshotWidget] 内置了一个委托（delegate），它会按照子组件本应被绘制的方式，原样绘制子组件的光栅图。不过，该委托同样可以用来高效地对子组件光栅图进行变换，并应用复杂的绘制效果。

{@tool snippet}

以下方法展示了如何高效地旋转子组件的光栅图。

```dart
void paint(PaintingContext context, Offset offset, Size size, ui.Image image, double pixelRatio) {
  const double radians = 0.5; // Could be driven by an animation.
  final Matrix4 transform = Matrix4.rotationZ(radians);
  context.canvas.transform(transform.storage);
  final Rect src = Rect.fromLTWH(0, 0, image.width.toDouble(), image.height.toDouble());
  final Rect dst = Rect.fromLTWH(offset.dx, offset.dy, size.width, size.height);
  final Paint paint = Paint()
    ..filterQuality = FilterQuality.medium;
  context.canvas.drawImageRect(image, src, dst, paint);
}
```

{@end-tool}

## 构造函数

### new

```dart
SnapshotPainter()
```

创建一个 [SnapshotPainter] 实例。

## 实例方法

### paint

```dart
void paint(
  PaintingContext context,
  Offset offset,
  Size size,
  PaintingContextCallback painter,
)
```

通过 [painter] 绘制子组件，同时应用本应在 [SnapshotPainter.paintSnapshot] 中绘制的各种效果。

当快照功能被禁用时，或使用了 [SnapshotMode.permissive] 且某个子平台视图（platform view）阻止了快照生成时，会调用该方法。

[offset] 和 [size] 分别是该渲染对象的位置和尺寸。

### paintSnapshot

```dart
void paintSnapshot(
  PaintingContext context,
  Offset offset,
  Size size,
  ui.Image image,
  Size sourceSize,
  double pixelRatio,
)
```

每当代表 [SnapshotWidget] 子组件的 [image] 需要被绘制时调用。

该图像是以物理像素分辨率进行光栅化的，绘制时应按 [pixelRatio] 进行缩小，以适配设备无关像素（device independent pixel）。

{@tool snippet}

以下方法展示了 [SnapshotPainter] 所使用委托的默认实现是如何绘制快照的。这里必须考虑到：图像的宽度和高度是以物理像素给出的，而绘制该图像时必须使用设备无关像素。也就是说，该图像的宽度和高度等于给定 `size` 的宽度和高度乘以 `pixelRatio`。此外，`image` 所捕获场景的实际尺寸并不是 `image.width` 或 `image.height`，而是 `sourceSize`，因为前者是经过四舍五入、并不精确的整数：

```dart
void paint(PaintingContext context, Offset offset, Size size, ui.Image image, Size sourceSize, double pixelRatio) {
  final Rect src = Rect.fromLTWH(0, 0, sourceSize.width, sourceSize.height);
  final Rect dst = Rect.fromLTWH(offset.dx, offset.dy, size.width, size.height);
  final Paint paint = Paint()
    ..filterQuality = FilterQuality.medium;
  context.canvas.drawImageRect(image, src, dst, paint);
}
```

{@end-tool}

### shouldRepaint

```dart
bool shouldRepaint(covariant SnapshotPainter oldPainter)
```

每当给 [SnapshotWidget] 对象提供了该快照组件委托类的新实例时，或每当用该委托类的新实例创建了新的 [SnapshotPainter] 对象时（这两种情况实质上等价，因为后者正是基于前者实现的），都会调用该方法。

如果新实例所代表的信息与旧实例不同，该方法应返回 true，否则应返回 false。

如果该方法返回 false，那么对 [paint] 的调用可能会被优化省略。

即使 [shouldRepaint] 返回 false，[paint] 方法仍有可能被调用（例如某个祖先或后代需要重绘时）。同样，[paint] 方法也有可能在完全不调用 [shouldRepaint] 的情况下被调用（例如当该盒子的大小发生变化时）。

更换委托不会使 [SnapshotWidget] 所保留的子组件图像自动更新，而应使用 [SnapshotController.clear] 来强制生成新的图像。

`oldPainter` 参数永远不会为 null。
