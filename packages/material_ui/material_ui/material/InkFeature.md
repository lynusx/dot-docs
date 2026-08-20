---
title: InkFeature
slug: InkFeature-class
---

A visual reaction on a piece of [Material].

To add an ink feature to a piece of [Material], obtain the [MaterialInkController] via [Material.of] and call [MaterialInkController.addInkFeature].

## 构造函数

### new

```dart
InkFeature({
  required MaterialInkController controller,
  required RenderBox referenceBox,
  VoidCallback? onRemoved,
})
```

Initializes fields for subclasses.

## 实例属性

### controller

no setter
The [MaterialInkController] associated with this [InkFeature].

Typically used by subclasses to call [MaterialInkController.markNeedsPaint] when they need to repaint.

### onRemoved

Called when the ink feature is no longer visible on the material.

### referenceBox

The render box whose visual position defines the frame of reference for this ink feature.

## 实例方法

### dispose

```dart
void dispose()
```

Free up the resources associated with this ink feature.

### paintFeature

```dart
void paintFeature(Canvas canvas, Matrix4 transform)
```

Override this method to paint the ink feature.

The transform argument gives the coordinate conversion from the coordinate system of the canvas to the coordinate system of the [referenceBox].
