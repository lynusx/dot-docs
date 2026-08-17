---
title: ImageDescriptor
slug: ImageDescriptor-class
---

对可通过 [Codec] 转换为 [Image] 的数据的描述符。

在解码图像数据之前，可用此类确定其高度、宽度和字节大小。

## 构造函数

### raw

```dart
ImageDescriptor.raw(
  ImmutableBuffer buffer, {
  required int width,
  required int height,
  int? rowBytes,
  required PixelFormat pixelFormat,
})
```

从原始图像像素创建一个图像描述符。

`pixels` 参数是像素数据，按 `pixelFormat` 描述的顺序打包为字节，再按行分组，从左到右、从上到下排列。

`rowBytes` 参数是数据缓冲区中每行像素所占的字节数。如果未指定，默认为 `width` 乘以给定 `format` 下每像素的字节数。

## 静态方法

### encoded

```dart
Future<ImageDescriptor> encoded(ImmutableBuffer buffer)
```

从某种受支持格式的已编码数据创建一个图像描述符。

## 实例属性

### bytesPerPixel

无设置器（no setter）
该图像每像素的字节数。

在 Web 上，此属性只支持 [raw] 图像。

### height

无设置器（no setter）
该图像的高度，单位为像素。

在 Web 上，此属性只支持 [raw] 图像。

### width

无设置器（no setter）
该图像的宽度，单位为像素。

在 Web 上，此属性只支持 [raw] 图像。

## 实例方法

### dispose

```dart
void dispose()
```

释放此对象占用的资源。调用此方法后，该对象将无法继续使用。

由于该原生函数会调用 Dart API（`Dart_SetNativeInstanceField`），因此不能是叶子调用。

### instantiateCodec

```dart
Future<Codec> instantiateCodec({
  int? targetWidth,
  int? targetHeight,
  TargetPixelFormat targetFormat = TargetPixelFormat.dontCare,
})
```

创建一个适合将缓冲区中的数据解码为 [Image] 的 [Codec] 对象。

如果只指定了 targetWidth 或 targetHeight 中的一个，另一个维度会按所给维度的宽高比缩放。

如果 targetWidth 或 targetHeight 小于等于零，会被当作 `null` 处理。
