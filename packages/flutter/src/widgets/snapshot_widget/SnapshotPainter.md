---
title: SnapshotPainter
slug: SnapshotPainter-class
---

A painter used to paint either a snapshot or the child widgets that would be a snapshot.

The painter can call [notifyListeners] to have the [SnapshotWidget] re-paint (re-using the same raster). This allows animations to be performed without re-snapshotting of children. For certain scale or perspective changing transforms, such as a rotation, this can be significantly faster than performing the same animation at the widget level.

By default, the [SnapshotWidget] includes a delegate that draws the child raster exactly as the child widgets would have been drawn. Nevertheless, this can also be used to efficiently transform the child raster and apply complex paint effects.

{@tool snippet}

The following method shows how to efficiently rotate the child raster.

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

Creates an instance of [SnapshotPainter].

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

Paint the child via [painter], applying any effects that would have been painted in [SnapshotPainter.paintSnapshot].

This method is called when snapshotting is disabled, or when [SnapshotMode.permissive] is used and a child platform view prevents snapshotting.

The [offset] and [size] are the location and dimensions of the render object.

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

Called whenever the [image] that represents a [SnapshotWidget]s child should be painted.

The image is rasterized at the physical pixel resolution and should be scaled down by [pixelRatio] to account for device independent pixels.

{@tool snippet}

The following method shows how the default implementation of the delegate used by the [SnapshotPainter] paints the snapshot. This must account for the fact that the image width and height will be given in physical pixels, while the image must be painted with device independent pixels. That is, the width and height of the image is the widget and height of the provided `size`, multiplied by the `pixelRatio`. In addition, the actual size of the scene captured by the `image` is not `image.width` or `image.height`, but indeed `sourceSize`, because the former is a rounded inaccurate integer:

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

Called whenever a new instance of the snapshot widget delegate class is provided to the [SnapshotWidget] object, or any time that a new [SnapshotPainter] object is created with a new instance of the delegate class (which amounts to the same thing, because the latter is implemented in terms of the former).

If the new instance represents different information than the old instance, then the method should return true, otherwise it should return false.

If the method returns false, then the [paint] call might be optimized away.

It's possible that the [paint] method will get called even if [shouldRepaint] returns false (e.g. if an ancestor or descendant needed to be repainted). It's also possible that the [paint] method will get called without [shouldRepaint] being called at all (e.g. if the box changes size).

Changing the delegate will not cause the child image retained by the [SnapshotWidget] to be updated. Instead, [SnapshotController.clear] can be used to force the generation of a new image.

The `oldPainter` argument will never be null.

