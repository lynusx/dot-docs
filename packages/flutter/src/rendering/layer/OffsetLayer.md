---
title: OffsetLayer
slug: OffsetLayer-class
---

一个相对其父图层有偏移量的图层。

偏移图层（offset layer）是高效重绘的关键，因为它们是由 [RenderObject] 树中的重绘边界（repaint boundary，见 [RenderObject.isRepaintBoundary]）创建的。当一个作为重绘边界的渲染对象被要求在某个 [PaintingContext] 中的给定偏移处进行绘制时，该渲染对象会先检查自己是否需要重绘。如果不需要，它会通过修改 [offset] 属性来复用其现有的 [OffsetLayer]（及其整棵子树），从而中断绘制遍历。

## 构造函数

### new

```dart
OffsetLayer({Offset offset = Offset.zero})
```

创建一个偏移图层。

[offset] 默认为零。在合成管线的合成阶段之前，此值必须非空。

## 实例属性

### offset

no setter
在父级坐标系中相对父节点的偏移量。

修改此属性后，必须显式地重新合成场景（详见 [Layer] 中的说明）。

在合成管线的合成阶段之前，[offset] 属性必须非空。

## 实例方法

### toImage

```dart
Future<ui.Image> toImage(Rect bounds, {double pixelRatio = 1.0})
```

捕获此图层及其子节点当前状态的一张图像。

返回的 [ui.Image] 包含未压缩的原始 RGBA 字节数据，会以 [bounds] 的左上角为偏移起点，尺寸等于 [bounds] 的大小乘以 [pixelRatio]。

[pixelRatio] 描述逻辑像素与输出图像大小之间的缩放比例，与设备的 [dart:ui.FlutterView.devicePixelRatio] 无关，因此指定 1.0（默认值）会让逻辑像素与图像中的输出像素形成一一对应的映射。

此 API 的功能类似于 [toImageSync]，区别在于它只会在光栅化（rasterization）完成后才返回。

另请参阅：

- [RenderRepaintBoundary.toImage]，渲染对象层面上的类似 API。
- [dart:ui.Scene.toImage]，了解关于返回图像的更多信息。

### toImageSync

```dart
ui.Image toImageSync(Rect bounds, {double pixelRatio = 1.0})
```

捕获此图层及其子节点当前状态的一张图像。

返回的 [ui.Image] 包含未压缩的原始 RGBA 字节数据，会以 [bounds] 的左上角为偏移起点，尺寸等于 [bounds] 的大小乘以 [pixelRatio]。

[pixelRatio] 描述逻辑像素与输出图像大小之间的缩放比例，与设备的 [dart:ui.FlutterView.devicePixelRatio] 无关，因此指定 1.0（默认值）会让逻辑像素与图像中的输出像素形成一一对应的映射。

此 API 的功能类似于 [toImage]，区别在于光栅化会在光栅线程（raster thread）上立即开始，图像会在光栅化完成之前就被返回。

另请参阅：

- [RenderRepaintBoundary.toImage]，渲染对象层面上的类似 API。
- [dart:ui.Scene.toImage]，了解关于返回图像的更多信息。
