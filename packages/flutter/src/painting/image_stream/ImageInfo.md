---
title: ImageInfo
slug: ImageInfo-class
---

一个 [dart:ui.Image] 对象及其对应的缩放比例。

一旦图像数据获取完成，[ImageStream] 对象会使用 ImageInfo 对象来表示该图像的实际数据。

[ImageInfo]（以及 [ui.Image]）的销毁约定不同于传统方式——传统方式中，对象应销毁自己创建的成员。此处的销毁约定如下：

- [ImageInfo] 会销毁 [image]，即便它是作为构造函数参数接收的。
- [ImageInfo] 预期由持有其引用的对象销毁，而不是由创建它的对象销毁。
- 预期同一时刻只有一个对象持有 [ImageInfo] 对象的引用。

安全提示：

- 若要在多个对象之间共享 [ImageInfo] 或 [ui.Image]，请使用 [clone] 方法，该方法不会克隆整个底层图像，而只克隆对图像的引用及相关信息。
- 将 [ui.Image] 或 [ImageInfo] 引用传递给另一个对象后，应释放该引用。

## 构造函数

### new

```dart
ImageInfo({required ui.Image image, double scale = 1.0, String? debugLabel})
```

根据给定的 [image] 和 [scale] 创建一个 [ImageInfo] 对象。

[debugLabel] 可用于标识该图像的来源。

有关销毁约定的详细信息，请参阅类说明。

## 实例属性

### debugLabel

用于调试目的的字符串，用于标识该图像的来源。

### image

原始图像像素。

在绘制该图像时，这是应传给 [Canvas.drawImage]、[Canvas.drawImageRect] 或 [Canvas.drawImageNine] 方法的对象。

### scale

以图像预期尺寸绘制时使用的线性缩放系数。

该缩放系数同时应用于宽度和高度。

{@template flutter.painting.imageInfo.scale}
例如，如果该值为 2.0，意味着每一个逻辑像素对应四个图像像素，且该图像的实际宽度和高度（由 [dart:ui.Image.width] 和 [dart:ui.Image.height] 属性给出）是绘制该图像时应使用的高度和宽度（例如传给 [Canvas.drawImage] 的参数）的两倍。
{@endtemplate}

### sizeBytes

无设置器
原始图像像素占用的字节大小。

## 实例方法

### clone

```dart
ImageInfo clone()
```

创建一个 [ImageInfo]，其中的 [image] 是克隆得到的。

当持有 [ImageInfo] 的客户端需要与另一个客户端共享该图像信息对象、且后续仍需访问底层图像数据（例如再次与另一个客户端共享）时，必须使用此方法。

有关销毁约定的详细信息，请参阅类说明。

另请参阅：

- [ui.Image.clone]，其中描述了克隆图像的方式和原因。

### dispose

```dart
void dispose()
```

销毁此对象。

调用此方法后，不应再使用该对象，也无法再对其本身或其所包含的图像进行克隆。

### isCloneOf

```dart
bool isCloneOf(ImageInfo other)
```

此 [ImageInfo] 是否为 `other` 的 [clone]。

此方法是对 [ui.Image.isCloneOf] 的便捷封装，适用于客户端在接收到新的图像引用时判断是否需要执行新的布局或绘制逻辑。

{@tool snippet}

以下示例展示了如何正确检查 [ImageInfo] 引用指向的是否为新的图像数据（此例中在一个设置器里进行检查）。

```dart
ImageInfo? get imageInfo => _imageInfo;
ImageInfo? _imageInfo;
set imageInfo (ImageInfo? value) {
  // 如果图像引用完全相同，则什么都不做。
  if (value == _imageInfo) {
    return;
  }
  // 如果它是当前引用的克隆，我们必须释放它，
  // 并且可以立即执行。由于底层图像并未改变，
  // 这里不需要再做其他额外的工作。
  if (value != null && _imageInfo != null && value.isCloneOf(_imageInfo!)) {
    value.dispose();
    return;
  }
  // 这是一个新的图像。释放旧的图像，
  // 并保留对新图像的引用。
  _imageInfo?.dispose();
  _imageInfo = value;
  // 执行确定尺寸、绘制图像等工作。
  // ...
}
```

{@end-tool}
