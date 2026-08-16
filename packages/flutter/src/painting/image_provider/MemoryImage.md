---
title: MemoryImage
slug: MemoryImage-class
---

将给定的 [Uint8List] 缓冲区解码为图片，并将其与给定的缩放比例关联。

提供给 [MemoryImage] 的 [bytes] 缓冲区，在传入之后不应再被修改。如果需要提供一个表示随时间变化的图片的 [ImageStream]，可以考虑创建 [ImageProvider] 的新子类，让其 [loadImage] 方法返回能够处理多张图片的 [ImageStreamCompleter] 子类。

另请参阅：

- [Image.memory]，是由 [MemoryImage] 支持的 [Image] 组件的简写形式。

## 构造函数

### new

```dart
const MemoryImage(Uint8List bytes, {double scale = 1.0})
```

创建一个对象，用于将 [Uint8List] 缓冲区解码为图片。

## 实例属性

### bytes

要解码为图片的字节。

这些字节表示已编码的图片数据，可以使用以下任意受支持的图片格式进行编码：{@macro dart.ui.imageFormats}

另请参阅：

- [PaintingBinding.instantiateImageCodecWithSize]

### scale

该图片 [ImageInfo] 对象中使用的缩放比例。

另请参阅：

- [ImageInfo.scale]，其中详细说明了此缩放比例的应用方式。
