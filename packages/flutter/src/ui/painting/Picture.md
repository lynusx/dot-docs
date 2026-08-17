---
title: Picture
slug: Picture-class
---

代表一系列已记录图形操作的对象。

要创建一个 [Picture]，请使用 [PictureRecorder]。

可以通过 [SceneBuilder.addPicture] 方法，使用 [SceneBuilder] 将 [Picture] 放入 [Scene]；也可以使用 [Canvas.drawPicture] 方法将 [Picture] 绘制到 [Canvas] 中。

## 静态属性

### onCreate

一个用于报告 picture 创建事件的回调。

相比直接使用 [onCreate]，更推荐使用 flutter/foundation.dart 中的 [MemoryAllocations]，因为 [MemoryAllocations] 支持注册多个回调。

### onDispose

一个用于报告 picture 释放事件的回调。

相比直接使用 [onDispose]，更推荐使用 flutter/foundation.dart 中的 [MemoryAllocations]，因为 [MemoryAllocations] 支持注册多个回调。

## 实例属性

### approximateBytesUsed

无设置器（no setter）
返回为此对象分配的字节数的近似值。

此 picture 的实际大小可能更大，尤其是当它包含对图像或其他大型对象的引用时。

### debugDisposed

无设置器（no setter）
此底层 picture 的引用是否已被 [dispose]。

此属性只有在启用断言时才返回有效值，不得在其他情况下使用。

## 实例方法

### dispose

```dart
void dispose()
```

释放此对象占用的资源。调用此方法后，该对象将无法继续使用。

### toImage

```dart
Future<Image> toImage(int width, int height)
```

根据此 picture 创建一张图像。

返回的图像宽度为 `width` 像素、高度为 `height` 像素。该 picture 会在 0（左）、0（上）、`width`（右）、`height`（下）的边界内栅格化，超出该边界的内容会被裁剪。

### toImageSync

```dart
Image toImageSync(
  int width,
  int height, {
  TargetPixelFormat targetFormat = TargetPixelFormat.dontCare,
})
```

同步创建此 picture 对应图像的一个句柄。

{@template dart.ui.painting.Picture.toImageSync}
返回的图像宽度为 [width] 像素、高度为 [height] 像素。该 picture 会在 0（左）、0（上）、[width]（右）、[height]（下）的边界内栅格化，超出该边界的内容会被裁剪。

该图像对象会同步创建并返回，但栅格化过程是异步的。如果栅格化失败，会在该图像被绘制到 [Canvas] 时抛出异常。

如果有可用的 GPU 上下文，此图像会被创建为 GPU 驻留资源，不会拷贝回主机，因此绘制效率更高。

如果没有可用的 GPU 上下文，该图像会在 CPU 上栅格化。

[targetFormat] 参数指定返回的 [Image] 的像素格式。如果指定为 [TargetPixelFormat.dontCare]，会根据 GPU 能力自动选择像素格式。
{@endtemplate}
